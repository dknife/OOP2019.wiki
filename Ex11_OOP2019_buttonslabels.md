``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class Labels extends JFrame {
	
	
	public Labels() {
		setTitle("Labels Test");
		setSize(500,300);
		
		Container c = (Container) getContentPane();
		c.setLayout(null);
		
		ImageIcon logo = new ImageIcon("./images/tu.jpg");
		ImageIcon spiderman = new ImageIcon("./images/spiderman.jpg");
		ImageIcon avengers = new ImageIcon("./images/avengers.jpg");
		JLabel l1 = new JLabel("레이블 테스트", logo, SwingConstants.CENTER);
		JButton l2 = new JButton(spiderman);
		JButton l3 = new JButton(avengers);
		l2.setBackground(Color.WHITE); l3.setBackground(Color.WHITE);
		JLabel l4 = new JLabel("이곳은 출력입니다.");
		l4.setHorizontalAlignment(SwingConstants.CENTER);
		l1.setLocation(0,0); l1.setSize(500,100);
		l2.setLocation(0,100); l2.setSize(250,100);
		l3.setLocation(250,100); l3.setSize(250,100);
		l4.setLocation(0,200); l4.setSize(500,100);
		
		c.add(l1);
		c.add(l2);
		c.add(l3);
		c.add(l4);
		
		setVisible(true);
	}
	public static void main(String[] argv) {
		new Labels();
	}
}

```