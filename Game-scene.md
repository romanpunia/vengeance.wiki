# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**
+ **OpenSSL**

# A simple game scene
Scene will have a textured non-movable floor, textured cube with physics that will fall on top of the floor, sun light with shadows and sky dome. By pressing \<E\> you can clone the original movable cube at camera's position and apply velocity on it, by pressing \<Q\> you can switch between zero gravity and normal gravity. Camera will have only two renderers: model renderer and light renderer. Application itself will be multithreaded, beware of that.

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer/components.h> // Will add components module (built-in components)
#include <vengeance/layer/renderers.h> // Will add renderers module (built-in renderers)

using namespace Vitex::Core;
using namespace Vitex::Compute;
using namespace Vitex::Trigonometry;
using namespace Vitex::Physics;
using namespace Vitex::Layer;
using namespace Vitex::Graphics;
using namespace Vitex::Scripting;

class MyGame : public HeavyApplication
{
public:
    explicit MyGame(Desc* Conf) : HeavyApplication(Conf)
    {
        /*
            Important: this will set all relative paths to resolve to executable directory path,
            by default working directory is either exe path dir or invoker path dir where invoker
            is for example a linux terminal with it's own working directory.

            This adjustment needs to be made when you are loading local assets, if you use only absolute paths,
            remote resources, depend on invoker's working dir or don't load anything then this is not needed.

            Also note that when you update content manager's environment path it also sets working dir to
            updated path.
        */
        OS::Directory::SetWorking(OS::Directory::GetModule()->c_str());
    }
    virtual ~MyGame() override = default;
    void Initialize() override
    {
        auto Diffuse = Content->LoadDeferred<Texture2D>("https://img.freepik.com/free-vector/simple-pattern-background_1319-147.jpg"); // Try to load a 2D texture from web server
        /*
            Try to load a model object from ./content/cube.obj,
            Vitex likes it's internal .XML, .JSON, .JSONB or .JSONB.GZ model format,
            but if it cannot recognize it like in this case it will use Assimp to
            convert from provided format to internal on the fly. If you want to speedup
            loading times then you must convert external format to internal using
            Vitex::Engine::Processors::Model::Import(...) to get a Schema* then you
            could save it to some file using content manager (compatible with skinned models),
            to load animation data for skinned models you must call Vitex::Engine::Processors::SkinAnimation::Import(...),
            save it then like you saved the mesh.
        */
        auto Cube = Content->Load<Model>("cube.obj");
        if (!Cube)
            return Stop(1); // Exit with code 0x1 if there is no model to show

        SceneGraph::Desc Init = SceneGraph::Desc::Get(this); // Generate a scene desc from application (fill pointers, below are default values)
        Init.Simulator.WaterNormal = Vector3::Zero(); // Physics simulator water normal
        Init.Simulator.Gravity = Vector3(0, -10.0f, 0); // Physics simulator gravity force and direction
        Init.Simulator.AirDensity = 1.2f; // Physics simulator air density
        Init.Simulator.WaterDensity = 0.0f; // Physics simulator water density
        Init.Simulator.WaterOffset = 0.0f; // Physics simulator water offset
        Init.Simulator.MaxDisplacement = 1000; // Physics simulator water displacement
        Init.Simulator.EnableSoftBody = false; // Physics simulator activate soft bodies
        Init.StartMaterials = 128; // Initial materials buffer size
        Init.StartEntities = 256; // Initial entities buffer size
        Init.StartComponents = 512; // Initial components buffer size (per component type)
        Init.GrowMargin = 128; // Material/entity/component buffer grow margin (if buffer does not have at least GM elements, it will be resized)
        Init.MaxUpdates = 256; // Max updates per tick for component indexing
        Init.PointsSize = 256; // Point light shadow map size (per cubemap face)
        Init.PointsMax = 4; // Max shadowed point lights visible on screen
        Init.SpotsSize = 512; // Spot light shadow map size
        Init.SpotsMax = 8; // Max shadowed spot lights visible on screen
        Init.LinesSize = 1024; // Line light shadow map size
        Init.LinesMax = 2; // Max shadowed line lights visible on screen
        Init.VoxelsSize = 128; // Voxel buffer map size (3D)
        Init.VoxelsMax = 4; // Max GI volumes visible on screen
        Init.GrowRate = 0.25f; // Material/entity/component buffer grow rate (percent)
        Init.RenderQuality = 1.0f; // Render quality of output buffers
        Init.EnableHDR = false; // Use HDR rendering
        Init.Mutations = true; // Allow event listeners and material/entity/component mutation callbacks

        Scene = new SceneGraph(Init); // Create a new scene using desc
        Simulator* Physics = Scene->GetSimulator(); // Get a simulator reference

        Material* FloorMaterial = Scene->AddMaterial(); // Add a material for this floor
        FloorMaterial->Surface.Diffuse = 0.90f; // Make material's diffuse color a bit darker
        FloorMaterial->Surface.Metallic = { 0.12f, 0.12f, 0.12f };
        FloorMaterial->SetName("floor-material"); // Set material name

        Material* TopMaterial = Scene->AddMaterial();
        TopMaterial->Surface.Metallic = { 0.12f, 0.12f, 0.12f };
        TopMaterial->SetName("top-material");

        // Await for external image to load (can be called when application has already been destroyed, must increase ref count to ensure resource availability)
        FloorMaterial->AddRef();
        TopMaterial->AddRef();
        Diffuse.When([FloorMaterial, TopMaterial](ExpectsContent<Texture2D*>&& Diffuse)
        {
            if (Diffuse)
            {
                FloorMaterial->SetDiffuseMap(*Diffuse); // Set a diffuse texture
                TopMaterial->SetDiffuseMap(*Diffuse);
            }
            Memory::Release(FloorMaterial); // Decrease ref count and may be delete them
            Memory::Release(TopMaterial);
            Memory::Release(*Diffuse); // Delete the texture
        });

        Entity* Floor = Scene->AddEntity(); // Add a new entity that will represent a floor
        {
            auto* Where = Floor->GetTransform();
            Where->SetPosition(Vector3(0.0f, -2.0f, 0.0f)); // Set XYZ position
            Where->SetScale(Vector3(50.0f, 1.0f, 50.0f)); // Set XYZ scale

            auto* Drawable = Floor->AddComponent<Components::Model>(); // Add a model component
            Drawable->TexCoord = Vector2(50.0f, 50.0f); // Set a texture scaling to map on object properly
            Drawable->SetDrawable(*Cube); // Set a model that should be drawn
            Drawable->SetMaterial(FloorMaterial); // Set floor material for each mesh of a model (if drawable is null or material is null then nothing will be drawn)

            auto* Body = Floor->AddComponent<Components::RigidBody>(); // Add a physics component of rigid body
            Body->Load(Physics->CreateCube(), 0.0f); // Add a cube collision shape and set a zero mass (static body)
        }
        Floor->SetName("floor");

        Entity* Top = Scene->AddEntity(); // Add a new entity that will represent a cube on top of the floor
        {
            auto* Where = Top->GetTransform();
            Where->SetPosition(Vector3(0.0f, 10.0f, 0.0f));

            auto* Drawable = Top->AddComponent<Components::Model>();
            Drawable->SetDrawable(*Cube);
            Drawable->SetMaterial(TopMaterial);
            Memory::Release(*Cube); // SetDrawable increases reference count so we must release this resource

            auto* Body = Top->AddComponent<Components::RigidBody>();
            Body->Load(Physics->CreateCube(), 100.0f); // Add a cube collision shape and set a non-zero mass so it won't be static
        }
        Top->SetName("top");

        Entity* Light = Scene->AddEntity(); // Add a new entity that will represent a sun
        {
            auto* Where = Light->GetTransform();
            Where->SetPosition(Vector3(-10.0f, 10.0f, -10.0f)); // Position is direction

            auto* Line = Light->AddComponent<Components::LineLight>();
            Line->Shadow.Enabled = true; // Enable shadows
            Line->Shadow.Softness = 16.0f; // Set softness
            Line->Shadow.Iterations = 64; // PCF iterations for soft shadows
            Line->Shadow.Bias = 0.00014f; // Shadow bias
            Line->Sky.Intensity = 14.0f; // Sky dome intensity
            Line->Emission = 4.5f; // Light intensity
        }
        Light->SetName("light");

        Entity* Camera = Scene->GetCameraEntity(); // Get camera entity (will return current camera or add a new entity with camera component)
        {
            auto* Where = Camera->GetTransform();
            Where->SetRotation(Vector3(Mathf::Deg2Rad() * 30.0f, 0.0f, 0.0f)); // Rotate down 30 degrees
            Where->SetPosition(Vector3(0.0f, 5.0f, -10.0f)); // Move back and up

            Camera->AddComponent<Components::FreeLook>(); // Add a component to rotate an entity based on cursor position
            Camera->AddComponent<Components::Fly>(); // Add a component to move an entity based on keyboard inputs
        }
        Camera->SetName("camera");

        auto* System = Scene->GetRenderer(); // Get current render system (will be returned from current camera)
        System->AddRenderer<Renderers::Model>(); // Add a model renderer to display models
        System->AddRenderer<Renderers::Lighting>(); // Add a lighting renderer to display: probe, point, spot, line, ambient lights and GI volumes
    }
    void Dispatch(Timer* Time) override
    {
        if (Activity->IsKeyDownHit(KeyCode::E)) // Copy an entity with name <top> and place it randomly when key E was pressed and then released
        {
            auto Entities = Scene->QueryByName("top"); // Fetch all entities matching that name
            if (!Entities.empty())
            {
                Entity* Copy = Scene->CloneEntity(Entities.front()); // Get first entity and perform a clone operation
                auto* Camera = Scene->GetCameraEntity();
                auto* Where = Camera->GetTransform();
                Copy->GetTransform()->SetPosition(Where->GetPosition()); // Move copied entity to current camera position
                Copy->SetName("top-copy"); // Change the name of a copy to something else to avoid querying it next time

                auto* Body = Copy->GetComponent<Components::RigidBody>(); // Get a rigid body component
                if (Body != nullptr) // Check just in case it does not exist
                {
                    Body->SetTransform(true); // Synchronize rigid body kinematically (non-physically affected maner in this case)
                    Body->GetBody()->SetLinearVelocity(Where->Forward() * 20.0f); // Accelerate body, set linear velocity to camera's forward vector (normal) multiplied by 20 units
                }
            }
        }
        else if (Activity->IsKeyDownHit(KeyCode::Q)) // Switch gravity between zero and default when key Q was pressed and then released
        {
            auto* Simulator = Scene->GetSimulator(); // Fetch a physics engine reference
            Simulator->SetGravity(Simulator->GetGravity().Y < 0.0f ? Vector3::Zero() : Scene->GetConf().Simulator.Gravity); // If last gravity was non-zero set to zero otherwise set to default from scene config
        }

        Scene->Dispatch(Time); // Perform synchronization if needed, dispatch events, transactions and gameplay logic (should be called from main thread)
    }
    void Publish(Timer* Time) override
    {
        Renderer->Clear(0, 0, 0);
        Renderer->ClearDepth();

        Scene->Publish(Time); // Enqueue rendering commands to GPU to draw to internal scene image buffer
        Scene->Submit(); // Draw a quad with internal scene image buffer

        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                if (Scene != nullptr) // Can be called before initialization or after scene destruction
                    Scene->ResizeBuffers(); // Resize all dynamic scene buffers as well as camera-only buffers
                break;
            case WindowState::Close:
                Activity->Message.Setup(AlertType::Warning, "My Game", "Do you want to exit the demo scene?"); // Show a popup to determine if we need to exit
                Activity->Message.Button(AlertConfirm::Escape, "No", 1); // Add cancel button with id #1
                Activity->Message.Button(AlertConfirm::Return, "Yes", 2); // Add accept button with id #2
                Activity->Message.Result([this](int Button)
                {
                    if (Button == 2) // If button pressed was with id #2 (Yes) then exit
                        Stop(); // Exit with code 0x0
                }); // Await for results (non-blocking)
                break;
            default:
                break;
        }
    }
};

int main()
{
    HeavyApplication::Desc Init;
    Init.GraphicsDevice.VSyncMode = VSync::On; // Enable VSync level 1 which will also lock the framerate to a maximum refreshrate of current monitor (higher level = less framerate)
    Init.Activity.FreePosition = true;
    Init.Activity.Maximized = true;
    Init.Activity.Title = "Demo";
    Init.Environment = "content"; // Directory to load content from

    Vitex::HeavyRuntime Scope;
    int ExitCode = Application::StartApp<MyGame>(&Init); // Easier way to start an app (will create and destroy), also returns exit code that can be used
    return ExitCode;
}
```

# Assets

Image will be downloaded from the internet or won't be shown. You will have to create a ./content folder near executable file with one file:
+ **cube.obj** (required)


cube.obj:
```r
o Cube
v 1.000000 1.000000 -1.000000
v 1.000000 -1.000000 -1.000000
v 1.000000 1.000000 1.000000
v 1.000000 -1.000000 1.000000
v -1.000000 1.000000 -1.000000
v -1.000000 -1.000000 -1.000000
v -1.000000 1.000000 1.000000
v -1.000000 -1.000000 1.000000
vn -0.0000 1.0000 -0.0000
vn -0.0000 -0.0000 1.0000
vn -1.0000 -0.0000 -0.0000
vn -0.0000 -1.0000 -0.0000
vn 1.0000 -0.0000 -0.0000
vn -0.0000 -0.0000 -1.0000
vt 1.000000 1.000000
vt 1.000000 1.000000
vt 1.000000 0.000000
vt 1.000000 0.000000
vt 1.000000 1.000000
vt 0.000000 1.000000
vt 1.000000 0.000000
vt 0.000000 0.000000
vt 1.000000 1.000000
vt 0.000000 1.000000
vt 1.000000 0.000000
vt 0.000000 1.000000
vt 0.000000 0.000000
vt 0.000000 0.000000
vt 0.000000 1.000000
vt 0.000000 0.000000
f 1/1/1 5/10/1 7/14/1 3/4/1
f 4/7/2 3/5/2 7/15/2 8/16/2
f 8/16/3 7/15/3 5/9/3 6/11/3
f 6/12/4 2/2/4 4/7/4 8/16/4
f 2/3/5 1/1/5 3/6/5 4/8/5
f 6/13/6 5/10/6 1/1/6 2/3/6
```
