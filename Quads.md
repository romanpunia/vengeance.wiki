# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Immediate rendering
This program will show how to create a simple quad using immediate mode rendering:

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer.h>

using namespace vitex::core;
using namespace vitex::compute;
using namespace vitex::trigonometry;
using namespace vitex::layer;
using namespace vitex::graphics;

// application basis
class my_app : public heavy_application
{
public:
    my_app(desc* conf) : heavy_application(conf)
    {
        // no need for extra initialization
    }
    void dispatch(timer* time) override
    {
        // check if escape was pressed to stop
        // the application
        if (activity->is_key_down_hit(key_code::escape))
            stop();
    }
    void publish(timer* time) override
    {
        float w = (float)renderer->get_render_target()->get_width();
        float h = (float)renderer->get_render_target()->get_height();
        float t = time->get_elapsed_mills();

        // set output window as render target
        renderer->set_target();
        // clear background color to black
        renderer->clear(0.0f, 0.0f, 0.0f);
        // clear depth buffer
        renderer->clear_depth();
        // begin immediate mode rendering,
        // you can have more than one begin/end,
        // under the hood they are using modern
        // API, so it's relatively cheap to use them
        renderer->im_begin();
        {
            // set transformation matrix to
            // change quad's position without
            // directly affecting vertices
            renderer->im_transform(
                matrix4x4::create_rotation_z(mathf::saturate_angle(mathf::deg2rad() * t * 0.05f)) *
                matrix4x4::create_translated_scale(vector3(w / 2.0f, h / 2.0f), vector3(h / 8.0f, h / 8.0f)) *
                matrix4x4::create_orthographic_off_center(0, w, h, 0.0f, -100.0f, 100.0f));

            // emit a vertex, this system doesn't
            // use indices, so we have to make 6
            // vertices instead of 4
            renderer->im_emit();
            // set position
            renderer->im_position(-0.5, 0.5f, 0);
            // set texcoord
            renderer->im_texcoord(0.0, 0.0);
            // set color
            renderer->im_color(0, 1, 1, 1);

            // emit next vertex ...
            renderer->im_emit();
            renderer->im_position(-0.5, -0.5f, 0);
            renderer->im_texcoord(0.0, -1.0);
            renderer->im_color(1, 0, 1, 1);

            // emit next vertex ...
            renderer->im_emit();
            renderer->im_position(0.5, -0.5f, 0);
            renderer->im_texcoord(1.0, -1.0);
            renderer->im_color(1, 1, 0, 1);

            // emit next vertex ...
            renderer->im_emit();
            renderer->im_position(0.5, 0.5f, 0);
            renderer->im_texcoord(1.0, 0.0);
            renderer->im_color(1, 1, 0, 1);

            // emit next vertex ...
            renderer->im_emit();
            renderer->im_position(-0.5, 0.5f, 0);
            renderer->im_texcoord(0.0, 0.0);
            renderer->im_color(0, 1, 1, 1);

            // emit next vertex ...
            renderer->im_emit();
            renderer->im_position(0.5, -0.5f, 0);
            renderer->im_texcoord(1.0, -1.0);
            renderer->im_color(1, 1, 0, 1);
        }
        // we have built our mesh, it's
        // time to draw it. it can be made
        // with end function
        renderer->im_end();

        // submit commands to GPU
        renderer->submit();
    }
    void window_event(window_state new_state, int x, int y) override
    {
        switch (new_state)
        {
            case window_state::resize:
                // resize buffers to keep up with window
                renderer->resize_buffers((unsigned int)x, (unsigned int)y);
                break;
            case window_state::close:
                // close app at first request
                stop();
                break;
        }
    }
};

int main()
{
    // init
    vitex::heavy_runtime scope;
    {
        heavy_application::desc init;
        // disable vsync to see how it goes
        init.graphics_device.vsync_mode = vsync::off;
        // window width is 500
        init.activity.width = 500;
        // window height is 500
        init.activity.height = 500;
        // window will be spawned at the
        // center of the screen
        init.activity.centered = true;
        // set some title
        init.activity.title = "My App";

        // run...
        heavy_application* app = new my_app(&init);
        app->start();
        app->release();
    }
    return 0;
}
```