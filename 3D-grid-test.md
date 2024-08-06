# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Grid test
Scene will have a camera and a 3D grid of colored cubes. 8,000 cubes will be shown. You can adjust amount of cubes and materials as well as spacing between cubes. By pressing \<E\> you can move all cubes in radius of 50 units towards camera's position. It may take a while to exit a program because it may need to delete large amounts of data.

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer/components.h>
#include <vengeance/layer/renderers.h>

using namespace Vitex::Core;
using namespace Vitex::Compute;
using namespace Vitex::Trigonometry;
using namespace Vitex::Layer;
using namespace Vitex::Graphics;

class MyGame : public HeavyApplication
{
public:
    explicit MyGame(Desc* Conf) : HeavyApplication(Conf)
    {
        OS::Directory::SetWorking(OS::Directory::GetModule()->c_str());
    }
    virtual ~MyGame() override = default;
    void Initialize() override
    {
        auto Cube = Content->Load<Model>("cube.obj");
        if (!Cube)
            return Stop(1);

        Scene = new SceneGraph(SceneGraph::Desc::Get(this));

        Entity* Camera = Scene->GetCameraEntity();
        Camera->AddComponent<Components::FreeLook>();
        Camera->AddComponent<Components::Fly>();

        auto* System = Scene->GetRenderer();
        System->AddRenderer<Renderers::Model>();

        const Vector3 Grid = 10.0f; // Amount of entities: 8000 (X * Y * Z * 8)
        const float Radius = 15.0f; // Radius between entities
        const size_t Materials = 32; // Amount of materials: 32

        for (size_t i = 0; i < Materials; i++) // Add random materials to use di
        {
            Material* Next = Scene->AddMaterial();
            Next->Surface.Diffuse = Vector3::RandomAbs(); // Random positive diffuse color
        }

        for (float X = -Grid.X; X < Grid.X; X++) // Add entities horizontally
        {
            for (float Y = -Grid.Y; Y < Grid.Y; Y++) // Add entities vertically
            {
                for (float Z = -Grid.Z; Z < Grid.Z; Z++) // Add entities in-depth
                {
                    Entity* Next = Scene->AddEntity();
                    Next->GetTransform()->SetPosition(Vector3(X, Y, Z) * Radius); // Set position based on XYZ index

                    auto* Drawable = Next->AddComponent<Components::Model>();
                    Drawable->SetDrawable(*Cube);
                    Drawable->SetMaterial(Scene->GetMaterial(Math<uint64_t>::Random(0, Materials))); // Use random material
                }
            }
        }
        Memory::Release(*Cube);
    }
    void Dispatch(Timer* Time) override
    {
        if (Activity->IsKeyDown(KeyCode::E)) // If key E is pressed then move all entities in range of 50 units towards camera's position
        {
            Vector3 To = Scene->GetCameraEntity()->GetTransform()->GetPosition(); // Fetch current camera's position
            for (auto* Item : Scene->QueryByPosition<Components::Model>(To, 50.0f)) // Iterate over entities in range (constant lookup time for for drawable components)
            {
                Transform* Where = Item->GetEntity()->GetTransform();
                const Vector3& From = Where->GetPosition();
                Vector3 Direction = (To - From).sNormalize(); // Direction between camera and entity position
                Where->Move(Direction * (float)Time->GetStep() * 30.0f); // Move entity in selected direction
            }
        }

        Scene->Dispatch(Time);
    }
    void Publish(Timer* Time) override
    {
        Renderer->Clear(0, 0, 0);
        Renderer->ClearDepth();

        Scene->Publish(Time);
        Scene->Submit();

        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                if (Scene != nullptr)
                    Scene->ResizeBuffers();
                break;
            case WindowState::Close:
                Stop();
                break;
            default:
                break;
        }
    }
};

int main()
{
    HeavyApplication::Desc Init;
    Init.GraphicsDevice.VSyncMode = VSync::On;
    Init.Activity.Maximized = true;
    Init.Environment = "content";

    Vitex::HeavyRuntime Scope;
    int ExitCode = Application::StartApp<MyGame>(&Init);
    return ExitCode;
}
```

# Assets

You will have to create a ./content folder near executable file with one file:
+ **cube.obj** [required](https://github.com/romanpunia/vengeance/wiki/Game-scene#Assets)

# P.S.

This test actually hits around 90 FPS when there are 729,001 entities (1.1 GB) in the scene (Grid = 45.0f). Machine specifications:
+ GPU -> RTX 3080 Ti
+ CPU -> AMD Ryzen 9 7900X
+ RAM -> 64 GB of 4800 Mhz