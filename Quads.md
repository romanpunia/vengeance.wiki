# Requirements
+ **D3D11** or **OpenGL**
+ **SDL2**

# Immediate rendering
This program will show how to create a simple quad using immediate mode rendering:

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer.h>

using namespace Vitex::Core;
using namespace Vitex::Compute;
using namespace Vitex::Trigonometry;
using namespace Vitex::Layer;
using namespace Vitex::Graphics;

// Application basis
class MyApp : public HeavyApplication
{
public:
    MyApp(Desc* Conf) : HeavyApplication(Conf)
    {
        // No need for extra initialization
    }
    void Dispatch(Timer* Time) override
    {
        // Check if Escape was pressed to stop
        // the application
        if (Activity->IsKeyDownHit(KeyCode::Escape))
            Stop();
    }
    void Publish(Timer* Time) override
    {
        float W = (float)Renderer->GetRenderTarget()->GetWidth();
        float H = (float)Renderer->GetRenderTarget()->GetHeight();
        float T = Time->GetElapsedMills();

        // Set output window as render target
        Renderer->SetTarget();
        // Clear background color to black
        Renderer->Clear(0.0f, 0.0f, 0.0f);
        // Clear depth buffer
        Renderer->ClearDepth();
        // Begin immediate mode rendering,
        // you can have more than one Begin/End,
        // under the hood they are using modern
        // API, so it's relatively cheap to use them
        Renderer->ImBegin();
        {
            // Set transformation matrix to
            // change quad's position without
            // directly affecting vertices
            Renderer->ImTransform(
                Matrix4x4::CreateRotationZ(Mathf::SaturateAngle(Mathf::Deg2Rad() * T * 0.05f)) *
                Matrix4x4::CreateTranslatedScale(Vector3(W / 2.0f, H / 2.0f), Vector3(H / 8.0f, H / 8.0f)) *
                Matrix4x4::CreateOrthographicOffCenter(0, W, H, 0.0f, -100.0f, 100.0f));

            // Emit a vertex, this system doesn't
            // use indices, so we have to make 6
            // vertices instead of 4
            Renderer->ImEmit();
            // Set position
            Renderer->ImPosition(-0.5, 0.5f, 0);
            // Set texcoord
            Renderer->ImTexCoord(0.0, 0.0);
            // Set color
            Renderer->ImColor(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(-0.5, -0.5f, 0);
            Renderer->ImTexCoord(0.0, -1.0);
            Renderer->ImColor(1, 0, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, -0.5f, 0);
            Renderer->ImTexCoord(1.0, -1.0);
            Renderer->ImColor(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, 0.5f, 0);
            Renderer->ImTexCoord(1.0, 0.0);
            Renderer->ImColor(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(-0.5, 0.5f, 0);
            Renderer->ImTexCoord(0.0, 0.0);
            Renderer->ImColor(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, -0.5f, 0);
            Renderer->ImTexCoord(1.0, -1.0);
            Renderer->ImColor(1, 1, 0, 1);
        }
        // We have built our mesh, it's
        // time to draw it. It can be made
        // with End function
        Renderer->ImEnd();

        // Submit commands to GPU
        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                // Resize buffers to keep up with window
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                break;
            case WindowState::Close:
                // Close app at first request
                Stop();
                break;
        }
    }
};

int main()
{
    // Init
    Vitex::HeavyRuntime Scope;
    {
        HeavyApplication::Desc Init;
        // Disable VSync to see how it goes
        Init.GraphicsDevice.VSyncMode = VSync::Off;
        // Window width is 500
        Init.Activity.Width = 500;
        // Window height is 500
        Init.Activity.Height = 500;
        // Window will be spawned at the
        // center of the screen
        Init.Activity.Centered = true;
        // Set some title
        Init.Activity.Title = "My App";

        // Run...
        HeavyApplication* App = new MyApp(&Init);
        App->Start();
        App->Release();
    }
    return 0;
}
```