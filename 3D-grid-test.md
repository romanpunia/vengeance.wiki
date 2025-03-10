# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Grid test
Scene will have a camera and a 3D grid of colored cubes. 8,000 cubes will be shown. You can adjust amount of cubes and materials as well as spacing between cubes. By pressing \<E\> you can move all cubes in radius of 50 units towards camera's position. It may take a while to exit a program because it may need to delete large amounts of data.

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer/components.h>
#include <vengeance/layer/renderers.h>

using namespace vitex::core;
using namespace vitex::compute;
using namespace vitex::trigonometry;
using namespace vitex::layer;
using namespace vitex::graphics;

class my_game : public heavy_application
{
public:
    explicit my_game(desc* conf) : heavy_application(conf)
    {
        os::directory::set_working(os::directory::get_module()->c_str());
    }
    virtual ~my_game() override = default;
    void initialize() override
    {
        auto cube = content->load<model>("cube.obj");
        if (!cube)
            return stop(1);

        scene = new scene_graph(scene_graph::desc::get(this));

        entity* camera = scene->get_camera_entity();
        camera->add_component<components::free_look>();
        camera->add_component<components::fly>();

        auto* system = scene->get_renderer();
        system->add_renderer<renderers::model>();

        const vector3 grid = 10.0f; // amount of entities: 8000 (x * y * z * 8)
        const float radius = 15.0f; // radius between entities
        const size_t materials = 32; // amount of materials: 32

        for (size_t i = 0; i < materials; i++) // add random materials to use di
        {
            material* next = scene->add_material();
            next->surface.diffuse = vector3::random_abs(); // random positive diffuse color
        }

        for (float x = -grid.x; x < grid.x; x++) // add entities horizontally
        {
            for (float y = -grid.y; y < grid.y; y++) // add entities vertically
            {
                for (float z = -grid.z; z < grid.z; z++) // add entities in-depth
                {
                    entity* next = scene->add_entity();
                    next->get_transform()->set_position(vector3(x, y, z) * radius); // set position based on XYZ index

                    auto* drawable = next->add_component<components::model>();
                    drawable->set_drawable(*cube);
                    drawable->set_material(scene->get_material(math<uint64_t>::random(0, materials))); // use random material
                }
            }
        }
        memory::release(*cube);
    }
    void dispatch(timer* time) override
    {
        if (activity->is_key_down(key_code::e)) // if key e is pressed then move all entities in range of 50 units towards camera's position
        {
            vector3 to = scene->get_camera_entity()->get_transform()->get_position(); // fetch current camera's position
            for (auto* item : scene->query_by_position<components::model>(to, 50.0f)) // iterate over entities in range (constant lookup time for for drawable components)
            {
                transform* where = item->get_entity()->get_transform();
                const vector3& from = where->get_position();
                vector3 direction = (to - from).snormalize(); // direction between camera and entity position
                where->move(direction * (float)time->get_step() * 30.0f); // move entity in selected direction
            }
        }

        scene->dispatch(time);
    }
    void publish(timer* time) override
    {
        renderer->clear(0, 0, 0);
        renderer->clear_depth();

        scene->publish(time);
        scene->submit();

        renderer->submit();
    }
    void window_event(window_state new_state, int x, int y) override
    {
        switch (new_state)
        {
            case window_state::resize:
                renderer->resize_buffers((unsigned int)x, (unsigned int)y);
                if (scene != nullptr)
                    scene->resize_buffers();
                break;
            case window_state::close:
                stop();
                break;
            default:
                break;
        }
    }
};

int main()
{
    heavy_application::desc init;
    init.graphics_device.vsync_mode = vsync::on;
    init.activity.maximized = true;
    init.environment = "content";

    vitex::heavy_runtime scope;
    int exit_code = application::start_app<my_game>(&init);
    return exit_code;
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