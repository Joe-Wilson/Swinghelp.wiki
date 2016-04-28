Welcome to the Swinghelp wiki!

Here's the code needed to use the library, there's a bit of extra stuff added to show some features.

    public class Main {

	    public static void main(String[] args) {

		    Display td = new Display(1000, 1000);
		    td.run();
	    }

    }

The display class:

    import java.awt.Graphics;
    import java.util.ArrayList;
    import java.util.ConcurrentModificationException;

    import lib.IOEvent;
    import lib.Window;

    public class Display extends Window {
	int x = 100, y = x;
	Graphics g = this.getGraphics();
	ArrayList<IOEvent> events;

	public Display(int width, int height) {
		super(width, height);
	}

	public void run() {
		boolean running = true;
		while (running) {

			draw();
			try {
				Thread.sleep(3);
			} catch (InterruptedException e) {

				e.printStackTrace();
			}

		}

	}

	public void draw() {
		events = reader.events;
		try {
			for (IOEvent e : events) {

				if (e.getType().equals("mouseDragged")) {
					g.fillRect(e.getX(), e.getY(), 100, 100);

				}
				if (e.getType().equals("mouseClicked")) {
					if (e.getButton() != 0) {
						System.out.println(e.getButton());
					}
				}
			}

		} catch (ConcurrentModificationException c) {

		}
	}
       }

