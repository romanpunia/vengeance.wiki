# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Window example
The following program shows how to open a window with content management and graphics device support, this example includes additional info about events, logging and graphics:

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer.h>

using namespace vitex::core;
using namespace vitex::compute;
using namespace vitex::layer;
using namespace vitex::graphics;
using namespace vitex::scripting;

// here we create a class inherited from layer::heavy_application,
// it will manage everything we need, you may also use the API
// without heavy_application class
class my_app : public heavy_application
{
public:
    explicit my_app(desc* conf) : heavy_application(conf)
    {
        // at this stage internal state is empty,
        // don't use inherited properties, we also
        // have application::desc class, it can be
        // used to configure external state

        // VI_INFO, VI_WARN and VI_ERROR are debugging
        // function that are used to log some info
        // they are working just like printf except that
        // they will fire logging callback, print file,
        // line, time and system possible error if any,
        // also they will print info directly to MSVC IDE,
        // if you are working there
        VI_INFO("[my_app] initialization");
    }
    ~my_app() override
    {
        // internal properties will be released
        // automatically, just destroy your stuff
        VI_INFO("[my_app] deinitialization");
    }
    promise<void> startup() override
    {
        // this method will be called after initialize(),
        // it is optional and is required in case if you
        // want to initialize something using coroutine
        // or other non-blocking method and for it to
        // finish before starting main program loop
        VI_INFO("[my_app] loading some async stuff...");
        return promise<void>::null(); // destination promise<void> will return without waiting or allocations, use promise<t>(t&&) for other types
    }
    promise<void> shutdown() override
    {
        // this method will be called before destructor,
        // it is required if you need to gracefully shutdown
        // specific scheduler based stuff, also here you will
        // still be able to call use any async call since
        // scheduler will still be active
        VI_INFO("[my_app] async deinitialization");
        return promise<void>::null();
    }
    void initialize() override
    {
        // internal state should be ready at this stage,
        // we can load some resources using layer::heavy_content_manager,
        // or configure graphics::activity (window) or anything else
        // for setup. by the way, here we can start some threads.
        // using method enqueue() we can tell engine to run some jobs
        // after initialization, it can also limit their frame rate to
        // some value. if something at this stage went wrong, we can
        // destroy the app by calling stop()
        VI_INFO("[my_app] loading some stuff...");
    }
    void script_hook() override
    {
        // this function will be called after initialization,
        // if you specified angel_script support. here we can
        // register vm interfaces using script::virtual_machine object.
        // these interfaces are persistent for each script::vm_context
        VI_INFO("[my_app] registering my script API...");
    }
    void dispatch(timer* time) override
    {
        // this method will be called every frame. you will get
        // a core::timer, it can be used to get elapsed time, delta
        // time, step time and other time-related stuff

        // here we check if a key was pressed once,
        // in this case we check for escape button,
        // if so, we tell our app to close.
        if (activity->is_key_down_hit(key_code::escape))
            stop();
    }
    void publish(timer* time) override
    {
        // this is a render function that will be called after update(),
        // here you can use renderer that is graphics::graphics_device, if
        // you specified support for rendering function

        // clear background color to black
        renderer->clear(0, 0, 0);
        // clear depth-stencil buffer
        renderer->clear_depth();
        // submit commands
        renderer->submit();
    }
    void key_event(key_code key, key_mod mod, int computed, int repeat, bool pressed) override
    {
        // this event will be received when any key was pressed,
        // with key is an enumeration for available keys, mod is
        // a special key that was pressed with key like SHIFT and CTRL,
        // computed is a virtual mapping of a key, repeat indicates repeater
        // key and pressed indicates the state of key
        VI_INFO("[my_app] key was %s", pressed ? "pressed" : "released");
    }
    void input_event(char* buffer, size_t length) override
    {
        // input event is called when we have received some UTF-8 text,
        // for example CTRL+v will run this event if it got any text,
        // key input will also receive this event
        VI_INFO("[my_app] got input:\n\t%.*s", length, buffer);
    }
    void wheel_event(int x, int y, bool horizontal) override
    {
        // wheel event will be called when cursor was scrolled
        // up/down or right/left, horizontal indicates direction,
        // x/y are the scrolling offset
        VI_INFO("[my_app] scrolled for %i, %i", x, y);
    }
    void window_event(window_state new_state, int x, int y) override
    {
        // here we receive any event related to window activity,
        // you can switch new_state and do different actions based
        // on this value, also you will get x/y that will be populated
        // with current mouse position if it has changed.
        switch (new_state)
        {
            // window was resized
            case window_state::resize:
                // tell renderer to resize internal buffers
                renderer->resize_buffers((unsigned int)x, (unsigned int)y);

                // do same actions on a scene if any
                if (scene != nullptr)
                    scene->resize_buffers();
                break;
                // we have received a close event
            case window_state::close:
                // so here we are setting up a message box, we can have only
                // one at a time.
                activity->message.setup(alert_type::warning, "MyApp", "Do you want to exit?");
                // add a no button that will act as not confirmed, with ID 1
                activity->message.button(alert_confirm::escape, "No", 1);
                // add a yes button that will act as confirmed, with ID 2
                activity->message.button(alert_confirm::defer, "Yes", 2);
                // this operation is async so we have to provide a callback
                // that will be called when result is received, we will get
                // a button id, one from specified
                activity->message.result([this](int button)
                {
                    // if yes button was selected we will close the app
                    if (button == 2)
                        stop();
                });
                break;
            default:
                // do nothing
                break;
        }
    }
};

int main()
{
    vitex::heavy_runtime scope;
    {
        // so here we specify how our app will work and what it should
        // initialize for us.
        heavy_application::desc interfacef;
        // use available render API as a rendering backend, D3D11 or OGL at the moment
        interfacef.graphics_device.backend = render_backend::automatic;
        // enable vsync
        interfacef.graphics_device.vsync_mode = vsync::on;
        // center the window
        interfacef.activity.centered = true;
        // set window width
        interfacef.activity.width = 600;
        // set window height
        interfacef.activity.height = 450;
        // use single-threaded model
        interfacef.scheduler.parallel = false;
        // search for resources in content directory that should be
        // located around executable
        interfacef.directory = "content";
        // how much thread workers do we want
        interfacef.threads = 0;
        // frame rate lock, zero means no lock
        interfacef.refreshrate.limit = 0.0f;
        // frame rate that must be maintained for fixed step update
        interfacef.refreshrate.stable = 120.0f;
        // specify what modules do you want not to be nullptr
        interfacef.usage =
            USE_GRAPHICS | // initialize renderer API
            USE_ACTIVITY | // initialize activity (window)
            // USE_AUDIO | // initialize audio device
            // USE_SCRIPTING | // initialize vm
            // USE_NETWORKING | // initialize network interfaces
            USE_PROCESSING; // initialize content manager
        // enable cursor rendering
        interfacef.cursor = true;

        // create a new instance of my_app and tell it
        // to initialize with desc
        auto* app = new my_app(&interfacef);
        // basic init done, now we will run the main loop
        // and start queued jobs
        app->start();
        // as soon as we get stop()
        // we will get here, so we will release our resources
        app->release();
    }
    return 0;
}
```