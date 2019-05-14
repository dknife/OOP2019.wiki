### MyJFrame.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MyJFrame extends JFrame {

	public MyJFrame() {
		setSize(1000,500);
		setTitle("This is my first window");
		setVisible(true);
		
		Container p = this.getContentPane();
		p.setLayout(new FlowLayout());
		
	}
}
```

### SwingStart.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class SwingStart {

	public static void main(String[] argv) {
		JFrame myFrame = new MyJFrame();

		
		JButton myButton1 = new JButton("First Button");
		myButton1.setSize(500,500);
		myButton1.setLocation(0, 0);
		JButton myButton2 = new JButton("Second Button");
		myButton2.setSize(500,500);
		myButton2.setLocation(500,0);
		
		myFrame.add(myButton1);
		myFrame.add(myButton2);
		
		
	}
}
```