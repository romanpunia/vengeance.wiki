# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Window example
The following program shows how to open a window with content management and graphics device support, this example includes additional info about events, logging and graphics:

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer.h>

using namespace Vitex::Core;
using namespace Vitex::Compute;
using namespace Vitex::Layer;
using namespace Vitex::Graphics;
using namespace Vitex::Scripting;

// Here we create a class inherited from Layer::HeavyApplication,
// it will manage everything we need, you may also use the API
// without HeavyApplication class
class MyApp : public HeavyApplication
{
public:
    explicit MyApp(Desc* Conf) : HeavyApplication(Conf)
    {
        // At this stage internal state is empty,
        // don't use inherited properties, we also
        // have Application::Desc class, it can be
        // used to configure external state

        // VI_INFO, VI_WARN and VI_ERROR are debugging
        // function that are used to log some info
        // they are working just like printf except that
        // they will fire logging callback, print file,
        // line, time and system possible error if any,
        // also they will print info directly to MSVC IDE,
        // if you are working there
        VI_INFO("[MyApp] initialization");
    }
    ~MyApp() override
    {
        // Internal properties will be released
        // automatically, just destroy your stuff
        VI_INFO("[MyApp] deinitialization");
    }
    Promise<void> Startup() override
    {
        // This method will be called after Initialize(),
        // it is optional and is required in case if you
        // want to initialize something using coroutine
        // or other non-blocking method and for it to
        // finish before starting main program loop
        VI_INFO("[MyApp] loading some async stuff...");
        return Promise<void>::Null(); // For Promise<void> will return without waiting or allocations, use Promise<T>(T&&) for other types
    }
    Promise<void> Shutdown() override
    {
        // This method will be called before destructor,
        // it is required if you need to gracefully shutdown
        // specific scheduler based stuff, also here you will
        // still be able to call use any async call since
        // scheduler will still be active
        VI_INFO("[MyApp] async deinitialization");
        return Promise<void>::Null();
    }
    void Initialize() override
    {
        // Internal state should be ready at this stage,
        // we can load some resources using Layer::HeavyContentManager,
        // or configure Graphics::Activity (window) or anything else
        // for setup. By the way, here we can start some threads.
        // Using method Enqueue() we can tell engine to run some jobs
        // after initialization, it can also limit their frame rate to
        // some value. If something at this stage went wrong, we can
        // destroy the app by calling Stop()
        VI_INFO("[MyApp] loading some stuff...");
    }
    void ScriptHook() override
    {
        // This function will be called after initialization,
        // if you specified AngelScript support. Here we can
        // register VM interfaces using Script::VirtualMachine object.
        // These interfaces are persistent for each Script::VMContext
        VI_INFO("[MyApp] registering my script API...");
    }
    void Dispatch(Timer* Time) override
    {
        // This method will be called every frame. You will get
        // a Core::Timer, it can be used to get elapsed time, delta
        // time, step time and other time-related stuff

        // Here we check if a key was pressed once,
        // in this case we check for Escape button,
        // if so, we tell our app to close.
        if (Activity->IsKeyDownHit(KeyCode::Escape))
            Stop();
    }
    void Publish(Timer* Time) override
    {
        // This is a render function that will be called after Update(),
        // here you can use Renderer that is Graphics::GraphicsDevice, if
        // you specified support for rendering function

        // Clear background color to black
        Renderer->Clear(0, 0, 0);
        // Clear depth-stencil buffer
        Renderer->ClearDepth();
        // Submit commands
        Renderer->Submit();
    }
    void KeyEvent(KeyCode Key, KeyMod Mod, int Virtual, int Repeat, bool Pressed) override
    {
        // This event will be received when any key was pressed,
        // with Key is an enumeration for available keys, Mod is
        // a special key that was pressed with Key like SHIFT and CTRL,
        // Virtual is a virtual mapping of a Key, Repeat indicates repeater
        // key and Pressed indicates the state of key
        VI_INFO("[MyApp] key was %s", Pressed ? "pressed" : "released");
    }
    void InputEvent(char* Buffer, size_t Length) override
    {
        // Input event is called when we have received some UTF-8 text,
        // for example CTRL+V will run this event if it got any text,
        // key input will also receive this event
        VI_INFO("[MyApp] got input:\n\t%.*s", Length, Buffer);
    }
    void WheelEvent(int X, int Y, bool Horizontal) override
    {
        // Wheel event will be called when cursor was scrolled
        // up/down or right/left, Horizontal indicates direction,
        // X/Y are the scrolling offset
        VI_INFO("[MyApp] scrolled for %i, %i", X, Y);
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        // Here we receive any event related to window activity,
        // you can switch NewState and do different actions based
        // on this value, also you will get X/Y that will be populated
        // with current mouse position if it has changed.
        switch (NewState)
        {
            // Window was resized
            case WindowState::Resize:
                // Tell renderer to resize internal buffers
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);

                // Do same actions on a scene if any
                if (Scene != nullptr)
                    Scene->ResizeBuffers();
                break;
                // We have received a close event
            case WindowState::Close:
                // So here we are setting up a message box, we can have only
                // one at a time.
                Activity->Message.Setup(AlertType::Warning, "MyApp", "Do you want to exit?");
                // Add a No button that will act as not confirmed, with ID 1
                Activity->Message.Button(AlertConfirm::Escape, "No", 1);
                // Add a Yes button that will act as confirmed, with ID 2
                Activity->Message.Button(AlertConfirm::Return, "Yes", 2);
                // This operation is async so we have to provide a callback
                // that will be called when result is received, we will get
                // a button id, one from specified
                Activity->Message.Result([this](int Button)
                {
                    // if Yes button was selected we will close the app
                    if (Button == 2)
                        Stop();
                });
                break;
            default:
                // Do nothing
                break;
        }
    }
};

int main()
{
    Vitex::HeavyRuntime Scope;
    {
        // So here we specify how our app will work and what it should
        // initialize for us.
        HeavyApplication::Desc Interface;
        // Use available render API as a rendering backend, D3D11 or OGL at the moment
        Interface.GraphicsDevice.Backend = RenderBackend::Automatic;
        // Enable VSync
        Interface.GraphicsDevice.VSyncMode = VSync::On;
        // Center the window
        Interface.Activity.Centered = true;
        // Set window width
        Interface.Activity.Width = 600;
        // Set window height
        Interface.Activity.Height = 450;
        // Use single-threaded model
        Interface.Scheduler.Parallel = false;
        // Search for resources in content directory that should be
        // located around executable
        Interface.Directory = "content";
        // How much thread workers do we want
        Interface.Threads = 0;
        // Frame rate lock, zero means no lock
        Interface.Refreshrate.Limit = 0.0f;
        // Frame rate that must be maintained for fixed step update
        Interface.Refreshrate.Stable = 120.0f;
        // Specify what modules do you want not to be nullptr
        Interface.Usage =
            USE_GRAPHICS | // Initialize renderer API
            USE_ACTIVITY | // Initialize activity (window)
            // USE_AUDIO | // Initialize audio device
            // USE_SCRIPTING | // Initialize VM
            // USE_NETWORKING | // Initialize network interfaces
            USE_PROCESSING; // Initialize content manager
        // Enable cursor rendering
        Interface.Cursor = true;

        // Create a new instance of MyApp and tell it
        // to initialize with Desc
        auto* App = new MyApp(&Interface);
        // Basic init done, now we will run the main loop
        // and start queued jobs
        App->Start();
        // As soon as we get Stop()
        // we will get here, so we will release our resources
        App->Release();
    }
    return 0;
}
```