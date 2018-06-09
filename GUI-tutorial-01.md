# Unmanaged Component Handling

The GUI is simple to use. It's very raw.

To create a Label:

    Label Hello = new Label("Hello World!");

You can give it a position with:

    Hello.Position = new Point(20, 30);

In your update loop, call the following functions:

    Hello.UpdateSetup();
    Hello.UpdateInput();
    Hello.Update();

For a Label, those functions won't do anything, but it's good to know that they are there.

And in the draw loop:

    s.Begin();
    Hello.Draw(s, new Rectangle(Hello.Left, Hello.Top, Hello.Width, Hello.Height));
    s.End();

The variable _s_ is a spritebatch.