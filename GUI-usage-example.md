# Requirements
+ **D3D11** or **OpenGL**
+ **OpenSSL**
+ **SDL2**

# GUI example
Embedded GUI library allows HTML and CSS usage, as well as MVC bindings, also there is support for AngelScript scripts. This example is pretty basic, here we are loading font, then injecting some CSS to \<head\>, then injecting some HTML to \<body\>. Twice a second we update FPS and frame time metrics.

```cpp
#include <vengeance/vengeance.h>
#include <vengeance/layer/renderers.h>

using namespace vitex::core;
using namespace vitex::compute;
using namespace vitex::layer;
using namespace vitex::graphics;

class my_game : public heavy_application
{
    ticker fps_timer;

public:
    explicit my_game(desc* conf) : heavy_application(conf)
    {
        fps_timer.delay = 200;
    }
    virtual ~my_game() override = default;
    void initialize() override
    {
        scene = new scene_graph(scene_graph::desc::get(this)); // create a new scene with default config
        entity* camera = scene->get_camera_entity(); // create and apply a new camera
        render_system* system = scene->get_renderer(); // fetch camera's renderer
        auto* UI = system->add_renderer<renderers::user_interface>()->get_context(); // add UI renderer and fetch it's context
        UI->load_font_face("https://fonts.gstatic.com/s/audiowide/v16/l7gdbjpo0cum0ckerWCdlg_O.woff2"); // try to load a font-face from remote URL (there is no embedded font so it must be present in order to render any text)
        UI->add_css(VI_STRINGIFY(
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
            })); // create a new DOM and apply this CSS on it (returns updated DOM); will add <style> tag to <head>; you can also load a CSS file which will add <link> to <head>

        auto HTML = UI->eval_html(VI_STRINGIFY(
            <div class="quad">
                <quad></quad>
            </div>
            <div class="metrics"></div>
        ));
        if (HTML)
            HTML->show(); // apply this HTML to current DOM and show it (returns updated DOM); will replace <body> inner HTML with provided value
    }
    void dispatch(timer* time) override
    {
        auto* UI = try_get_ui();
        activity->dispatch(UI->calculate_idle_timeout_ms(10)); // sleep up to 10ms if no repaint is required by GUI
        if (fps_timer.tick_event(time->get_elapsed_mills()))
        {
            UI->replace_html(".metrics", stringify::text(VI_STRINGIFY(
                <p>%i <span>fps</span></p>
                <p>%f <span>ms</span></p>
            ), (int)time->get_frames(), time->get_step() * 1000.0)); // fetch current GUI context and replace inner HTML of element that is matching ".metrics" selector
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
    init.activity.free_position = true;
    init.activity.maximized = true;
    init.activity.title = "Demo";

    vitex::heavy_runtime scope;
    int exit_code = application::start_app<my_game>(&init);
    return exit_code;
}
```
