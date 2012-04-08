## What is Vaca?

Vaca means _Visual Application Components Abstraction_, a library to program applications for Windows using C++ language and classes, with a simple OOP approach (STL, Signal/Slot). It's a wrapper for the Win32 API, but with additional functionality like dockable tool bars and layout managers.

## API Examples

Here a simple _Hello World_ in Vaca:

    #include <Vaca/Vaca.h>

    using namespace Vaca;

    class MainFrame : public Frame
    {
      Label label;
    public:
      MainFrame() : Frame("Vaca Example")
                  , label("Hello World!", this) {
        setLayout(new ClientLayout);
        setSize(getPreferredSize());
      }
    };

    int VACA_MAIN()
    {
      Application app;
      MainFrame frm;
      frm.setVisible(true);
      app.run();
      return 0;
    }

This is a variation, there is no need to extend the `Frame` class:

    #include <Vaca/Vaca.h>

    using namespace Vaca;

    int VACA_MAIN()
    {
      Application app;
      Frame frm("Vaca Example");
      Label label("Hello World!", &frm);
      frm.setLayout(new ClientLayout);
      frm.setSize(frm.getPreferredSize());
      frm.setVisible(true);
      app.run();
      return 0;
    }
