``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class mainWindow extends JFrame {
	
	public mainWindow() {
		setSize(1000,500);
		setTitle("This is my first window");
		setVisible(true);
		getContentPane().setLayout(new FlowLayout());
		add(new JButton("hello"));
		add(new JButton("swing"));
	}
	
	public static void main(String argv[]) {
		new mainWindow();
	}
}
```