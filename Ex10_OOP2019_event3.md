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
		c.add(new JButton("동"), BorderLayout.EAST);
		c.add(new JButton("서"), BorderLayout.WEST);
		c.add(new JButton("남"), BorderLayout.SOUTH);
		JButton finishButton = new JButton("종료");
		c.add(finishButton, BorderLayout.NORTH);
		JButton actionButton = new JButton("강영민");
		c.add(actionButton, BorderLayout.CENTER);
		
		MyActionListener aList = new MyActionListener();
		actionButton.addActionListener(aList);
		
		
		finishButton.addActionListener(new MyActionListenerFinisher());
		finishButton.addActionListener(aList);
		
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

### MyActionListenerFinisher.java
``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class MyActionListenerFinisher implements ActionListener {
	public void actionPerformed(ActionEvent e) {
		System.exit(0);
	}
}

```
