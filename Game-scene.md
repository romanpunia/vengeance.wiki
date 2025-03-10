# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**
+ **OpenSSL**

# A simple game scene
Scene will have a textured non-movable floor, textured cube with physics that will fall on top of the floor, sun light with shadows and sky dome. By pressing \<E\> you can clone the original movable cube at camera's position and apply velocity on it, by pressing \<Q\> you can switch between zero gravity and normal gravity. Camera will have only two renderers: model renderer and light renderer. Application itself will be multithreaded, beware of that.

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer/components.h> // will add components module (built-in components)
#include <vengeance/layer/renderers.h> // will add renderers module (built-in renderers)

using namespace vitex::core;
using namespace vitex::compute;
using namespace vitex::trigonometry;
using namespace vitex::physics;
using namespace vitex::layer;
using namespace vitex::graphics;
using namespace vitex::scripting;

class my_game : public heavy_application
{
public:
    explicit my_game(desc* conf) : heavy_application(conf)
    {
        /*
            important: this will set all relative paths to resolve to executable directory path,
            by default working directory is either exe path dir or invoker path dir where invoker
            is for example a linux terminal with it's own working directory.

            this adjustment needs to be made when you are loading local assets, if you use only absolute paths,
            remote resources, depend on invoker's working dir or don't load anything then this is not needed.

            also note that when you update content manager's environment path it also sets working dir to
            updated path.
        */
        os::directory::set_working(os::directory::get_module()->c_str());
    }
    virtual ~my_game() override = default;
    void initialize() override
    {
        auto diffuse = content->load_deferred<texture_2d>("https://img.freepik.com/free-vector/simple-pattern-background_1319-147.jpg"); // try to load a 2D texture from web server
        /*
            try to load a model object from ./content/cube.obj,
            vitex likes it's internal .XML, .JSON, .JSONB or .JSONB.GZ model format,
            but if it cannot recognize it like in this case it will use assimp to
            convert from provided format to internal on the fly. if you want to speedup
            loading times then you must convert external format to internal using
            vitex::engine::processors::model::import(...) to get a schema* then you
            could save it to some file using content manager (compatible with skinned models),
            to load animation data for skinned models you must call vitex::engine::processors::skin_animation::import(...),
            save it then like you saved the mesh.
        */
        auto cube = content->load<model>("cube.obj");
        if (!cube)
            return stop(1); // exit with code 0x1 if there is no model to show

        scene_graph::desc init = scene_graph::desc::get(this); // generate a scene desc from application (fill pointers, below are default values)
        init.simulator.water_normal = vector3::zero(); // physics simulator water normal
        init.simulator.gravity = vector3(0, -10.0f, 0); // physics simulator gravity force and direction
        init.simulator.air_density = 1.2f; // physics simulator air density
        init.simulator.water_density = 0.0f; // physics simulator water density
        init.simulator.water_offset = 0.0f; // physics simulator water offset
        init.simulator.max_displacement = 1000; // physics simulator water displacement
        init.simulator.enable_soft_body = false; // physics simulator activate soft bodies
        init.start_materials = 128; // initial materials buffer size
        init.start_entities = 256; // initial entities buffer size
        init.start_components = 512; // initial components buffer size (per component type)
        init.grow_margin = 128; // material/entity/component buffer grow margin (if buffer does not have at least GM elements, it will be resized)
        init.max_updates = 256; // max updates per tick for component indexing
        init.points_size = 256; // point light shadow map size (per cubemap face)
        init.points_max = 4; // max shadowed point lights visible on screen
        init.spots_size = 512; // spot light shadow map size
        init.spots_max = 8; // max shadowed spot lights visible on screen
        init.lines_size = 1024; // line light shadow map size
        init.lines_max = 2; // max shadowed line lights visible on screen
        init.grow_rate = 0.25f; // material/entity/component buffer grow rate (percent)
        init.render_quality = 1.0f; // render quality of output buffers
        init.enable_hdr = false; // use HDR rendering
        init.mutations = true; // allow event listeners and material/entity/component mutation callbacks

        scene = new scene_graph(init); // create a new scene using desc
        simulator* physics = scene->get_simulator(); // get a simulator reference

        material* floor_material = scene->add_material(); // add a material for this floor
        floor_material->surface.diffuse = 0.90f; // make material's diffuse color a bit darker
        floor_material->surface.metallic = { 0.12f, 0.12f, 0.12f };
        floor_material->set_name("floor-material"); // set material name

        material* top_material = scene->add_material();
        top_material->surface.metallic = { 0.12f, 0.12f, 0.12f };
        top_material->set_name("top-material");

        // await for external image to load (can be called when application has already been destroyed, must increase ref count to ensure resource availability)
        floor_material->add_ref();
        top_material->add_ref();
        diffuse.when([floor_material, top_material](expects_content<texture_2d*>&& diffuse)
        {
            if (diffuse)
            {
                floor_material->set_diffuse_map(*diffuse); // set a diffuse texture
                top_material->set_diffuse_map(*diffuse);
            }
            memory::release(floor_material); // decrease ref count and may be delete them
            memory::release(top_material);
            memory::release(*diffuse); // deinit the texture
        });

        entity* floor = scene->add_entity(); // add a new entity that will represent a floor
        {
            auto* where = floor->get_transform();
            where->set_position(vector3(0.0f, -2.0f, 0.0f)); // set XYZ position
            where->set_scale(vector3(50.0f, 1.0f, 50.0f)); // set XYZ scale

            auto* drawable = floor->add_component<components::model>(); // add a model component
            drawable->texcoord = vector2(50.0f, 50.0f); // set a texture scaling to map on object properly
            drawable->set_drawable(*cube); // set a model that should be drawn
            drawable->set_material(floor_material); // set floor material for each mesh of a model (if drawable is null or material is null then nothing will be drawn)

            auto* body = floor->add_component<components::rigid_body>(); // add a physics component of rigid body
            body->load(physics->create_cube(), 0.0f); // add a cube collision shape and set a zero mass (static body)
        }
        floor->set_name("floor");

        entity* top = scene->add_entity(); // add a new entity that will represent a cube on top of the floor
        {
            auto* where = top->get_transform();
            where->set_position(vector3(0.0f, 10.0f, 0.0f));

            auto* drawable = top->add_component<components::model>();
            drawable->set_drawable(*cube);
            drawable->set_material(top_material);
            memory::release(*cube); // set_drawable increases reference count so we must release this resource

            auto* body = top->add_component<components::rigid_body>();
            body->load(physics->create_cube(), 100.0f); // add a cube collision shape and set a non-zero mass so it won't be static
        }
        top->set_name("top");

        entity* light = scene->add_entity(); // add a new entity that will represent a sun
        {
            auto* where = light->get_transform();
            where->set_position(vector3(-10.0f, 10.0f, -10.0f)); // position is direction

            auto* line = light->add_component<components::line_light>();
            line->shadow.enabled = true; // enable shadows
            line->shadow.softness = 2.0f; // set softness
            line->shadow.iterations = 64; // PCF iterations for soft shadows
            line->shadow.bias = 0.00005f; // shadow bias
            line->sky.intensity = 14.0f; // sky dome intensity
            line->emission = 4.5f; // light intensity
        }
        light->set_name("light");

        entity* camera = scene->get_camera_entity(); // get camera entity (will return current camera or add a new entity with camera component)
        {
            auto* where = camera->get_transform();
            where->set_rotation(vector3(mathf::deg2rad() * 30.0f, 0.0f, 0.0f)); // rotate down 30 degrees
            where->set_position(vector3(0.0f, 5.0f, -10.0f)); // move back and up

            camera->add_component<components::free_look>(); // add a component to rotate an entity based on cursor position
            camera->add_component<components::fly>(); // add a component to move an entity based on keyboard inputs
        }
        camera->set_name("camera");

        auto* system = scene->get_renderer(); // get current render system (will be returned from current camera)
        system->add_renderer<renderers::model>(); // add a model renderer to display models
        system->add_renderer<renderers::lighting>(); // add a lighting renderer to display: probe, point, spot, line, ambient lights and GI volumes
    }
    void dispatch(timer* time) override
    {
        if (activity->is_key_down_hit(key_code::e)) // copy an entity with name <top> and place it randomly when key e was pressed and then released
        {
            auto entities = scene->query_by_name("top"); // fetch all entities matching that name
            if (!entities.empty())
            {
                entity* copy = scene->clone_entity(entities.front()); // get first entity and perform a clone operation
                auto* camera = scene->get_camera_entity();
                auto* where = camera->get_transform();
                copy->get_transform()->set_position(where->get_position()); // move copied entity to current camera position
                copy->set_name("top-copy"); // change the name of a copy to something else to avoid querying it next time

                auto* body = copy->get_component<components::rigid_body>(); // get a rigid body component
                if (body != nullptr) // check just in case it does not exist
                {
                    body->set_transform(true); // synchronize rigid body kinematically (non-physically affected maner in this case)
                    body->get_body()->set_linear_velocity(where->forward() * 20.0f); // accelerate body, set linear velocity to camera's forward vector (normal) multiplied by 20 units
                }
            }
        }
        else if (activity->is_key_down_hit(key_code::q)) // match gravity between zero and default when key q was pressed and then released
        {
            auto* simulator = scene->get_simulator(); // fetch a physics engine reference
            simulator->set_gravity(simulator->get_gravity().y < 0.0f ? vector3::zero() : scene->get_conf().simulator.gravity); // if last gravity was non-zero set to zero otherwise set to default from scene config
        }

        scene->dispatch(time); // perform synchronization if needed, dispatch events, transactions and gameplay logic (should be called from main thread)
    }
    void publish(timer* time) override
    {
        renderer->clear(0, 0, 0);
        renderer->clear_depth();

        scene->publish(time); // enqueue rendering commands to GPU to draw to internal scene image buffer
        scene->submit(); // draw a quad with internal scene image buffer

        renderer->submit();
    }
    void window_event(window_state new_state, int x, int y) override
    {
        switch (new_state)
        {
            case window_state::resize:
                renderer->resize_buffers((unsigned int)x, (unsigned int)y);
                if (scene != nullptr) // can be called before initialization or after scene destruction
                    scene->resize_buffers(); // resize all dynamic scene buffers as well as camera-only buffers
                break;
            case window_state::close:
                activity->message.setup(alert_type::warning, "My Game", "Do you want to exit the demo scene?"); // show a popup to determine if we need to exit
                activity->message.button(alert_confirm::escape, "No", 1); // add cancel button with id #1
                activity->message.button(alert_confirm::defer, "Yes", 2); // add accept button with id #2
                activity->message.result([this](int button)
                {
                    if (button == 2) // if button pressed was with id #2 (yes) then exit
                        stop(); // exit with code 0x0
                }); // await for results (non-blocking)
                break;
            default:
                break;
        }
    }
};

int main()
{
    heavy_application::desc init;
    init.graphics_device.vsync_mode = vsync::on; // enable vsync level 1 which will also lock the framerate to a maximum refreshrate of current monitor (higher level = less framerate)
    init.activity.free_position = true;
    init.activity.maximized = true;
    init.activity.title = "Demo";
    init.environment = "content"; // directory to load content from

    vitex::heavy_runtime scope;
    int exit_code = application::start_app<my_game>(&init); // easier way to start an app (will create and destroy), also returns exit code that can be used
    return exit_code;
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
