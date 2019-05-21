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
		
		JButton EastButton = new JButton("동");
		JButton WestButton = new JButton("서");
		JButton SouthButton = new JButton("남");
		JButton actionButton = new JButton("출력");
		JButton finishButton = new JButton("종료");
		
		c.add(EastButton, BorderLayout.EAST);
		c.add(WestButton, BorderLayout.WEST);		
		c.add(SouthButton, BorderLayout.SOUTH);
		c.add(actionButton, BorderLayout.CENTER);
		c.add(finishButton, BorderLayout.NORTH);
		
		
		MyActionListener printAction = new MyActionListener();
		actionButton.addActionListener(printAction);
		EastButton.addActionListener(printAction);
		WestButton.addActionListener(printAction);
		
		finishButton.addActionListener(new MyActionListenerFinisher());		
		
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
		JButton btn = (JButton) e.getSource();
		String txt = btn.getText();		
		if (txt.equals("출력")) {
			System.out.print("Hello World ");
		}
		else {
			System.out.print(txt+ "버튼은 동작하지 않습니다.");
		}
		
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
