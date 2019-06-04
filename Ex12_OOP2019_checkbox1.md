``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class Test extends JFrame {
	public Test() {
		setTitle("checkbox test");
		setSize(500,500);
		setLayout(new FlowLayout());
		
		JCheckBox bob = new JCheckBox("밥");
		JCheckBox guk = new JCheckBox("국");
		
		ImageIcon image = new ImageIcon("./images/banchan.jpg");
		ImageIcon sImage = new ImageIcon("./images/banchanChecked.jpg");
		JCheckBox banchan = new JCheckBox(image);
		banchan.setSelectedIcon(sImage);
		
		add(bob);
		add(guk);
		add(banchan);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new Test();
	}
}

```