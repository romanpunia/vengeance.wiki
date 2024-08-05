# Requirements
+ **D3D11** or **OpenGL**
+ **OpenSSL**
+ **SDL2**

# GUI example
Embedded GUI library allows HTML and CSS usage, as well as MVC bindings, also there is support for AngelScript scripts. This example is pretty basic, here we are loading font, then injecting some CSS to \<head\>, then injecting some HTML to \<body\>. Twice a second we update FPS and frame time metrics.

```cpp
#include <vitex/vitex.h>
#include <vitex/engine/renderers.h>

using namespace Vitex::Core;
using namespace Vitex::Compute;
using namespace Vitex::Engine;
using namespace Vitex::Graphics;

class MyGame : public Application
{
public:
    explicit MyGame(Application::Desc* Conf) : Application(Conf)
    {
    }
    virtual ~MyGame() override = default;
    void Initialize() override
    {
        Scene = new SceneGraph(SceneGraph::Desc::Get(this)); // Create a new scene with default config
        Entity* Camera = Scene->GetCameraEntity(); // Create and apply a new camera
        RenderSystem* System = Scene->GetRenderer(); // Fetch camera's renderer
        auto* UI = System->AddRenderer<Renderers::UserInterface>()->GetContext(); // Add UI renderer and fetch it's context
        UI->LoadFontFace("https://fonts.gstatic.com/s/audiowide/v16/l7gdbjpo0cum0ckerWCdlg_O.woff2"); // Try to load a font-face from remote URL (there is no embedded font so it must be present in order to render any text)
        UI->AddCSS(VI_STRINGIFY(
            .quad {
                width: 100%;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
            }
            .metrics {
                font-family: "Audiowide";
                font-size: 16px;
                position: absolute;
                top: 6px;
                left: 6px;
                padding: 6px 8px;
                border: 1px #333;
                border-radius: 6px;
                width: 160px;
                display: block;
                background-color: #101010;
            }
            body {
                position: relative;
                width: 100%;
                height: 100%;
            }
            p {
                display: block;
                color: #32a852;
            }
            span {
                color: #fafafa;
            }
            quad {
                background-color: yellow;
                width: 200px;
                height: 200px;
            }
            quad:hover {
                animation: 6s linear infinite alternate quad-animation;
            }
            @keyframes quad-animation {
                from { }
                to { transform: rotateZ(360deg); }
            })); // Create a new DOM and apply this CSS on it (returns updated DOM); will add <style> tag to <head>; you can also load a CSS file which will add <link> to <head>

        auto HTML = UI->EvalHTML(VI_STRINGIFY(
            <div class="quad">
                <quad></quad>
            </div>
            <div class="metrics"></div>
        ));
        if (HTML)
            HTML->Show(); // Apply this HTML to current DOM and show it (returns updated DOM); will replace <body> inner HTML with provided value
    }
    void Dispatch(Timer* Time) override
    {
        auto* UI = TryGetUI();
        Activity->Dispatch(UI->GetIdleTimeoutMs(10)); // Sleep up to 10ms if no repaint is required by GUI
        UI->ReplaceHTML(".metrics", Stringify::Text(VI_STRINGIFY(
            <p>%i <span>fps</span></p>
            <p>%f <span>ms</span></p>
        ), (int)Time->GetFrames(), Time->GetStep() * 1000.0)); // Fetch current GUI context and replace inner HTML of element that is matching ".metrics" selector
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
    Application::Desc Init;
    Init.Activity.FreePosition = true;
    Init.Activity.Maximized = true;
    Init.Activity.Title = "Demo";

    Vitex::Runtime Scope((uint32_t)Vitex::Preset::Game);
    int ExitCode = Application::StartApp<MyGame>(&Init);
    return ExitCode;
}
```
