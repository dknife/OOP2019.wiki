### EventHandling.java

``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class EventHandling extends JFrame {
	public EventHandling () {
		this.setSize(400,400);
		this.setTitle("buttons");
		this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = this.getContentPane();
		c.setLayout(new BorderLayout(10, 5));
		c.add(new Button("동"), BorderLayout.EAST);
		c.add(new Button("서"), BorderLayout.WEST);
		c.add(new Button("남"), BorderLayout.SOUTH);
		c.add(new Button("북"), BorderLayout.NORTH);
		c.add(new Button("강영민"), BorderLayout.CENTER);
		
		setVisible(true);
		
	}
	
	public static void main(String[] argv) {
		new EventHandling();
	}

}

```


### MyActionListener.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MyActionListener implements ActionListener {
	public void actionPerformed(ActionEvent e) {
		System.out.println("Hello World");
	}
}
```