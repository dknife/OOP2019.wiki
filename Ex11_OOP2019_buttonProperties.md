``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class ButtonsTest extends JFrame {
	private class myActionListener implements ActionListener {
		public void actionPerformed(ActionEvent e) {
			JButton btn = (JButton) e.getSource();
			Point p = btn.getLocation();
			JFrame frame = (JFrame) btn.getTopLevelAncestor();
			frame.setTitle(p.x+","+p.y+"에 있는 버튼 클릭");
		}		
	}
	
	public ButtonsTest() {
		setSize(400,600);
		setTitle("아무일도 없었다");
		setVisible(true);
		
		Container c = (Container) getContentPane();
		c.setLayout(new FlowLayout());
		
		// Add three buttons
		JButton b1 = new JButton("노랑 위에 마젠타");
		JButton b2 = new JButton("Inactive Button");
		JButton b3 = new JButton("Get Button Loc");
		c.add(b1);
		c.add(b2);
		c.add(b3);
		b1.setBackground(Color.YELLOW);
		b1.setForeground(Color.MAGENTA);
		b1.setFont(new Font("휴먼둥근헤드라인", Font.ITALIC, 20));
		b2.setEnabled(false);
		
		myActionListener al = new myActionListener();
		b1.addActionListener(al);
		b2.addActionListener(al);
		b3.addActionListener(al);
	}
	public static void main(String[] argv) {
		new ButtonsTest();
	}

}

```