``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class Test extends JFrame {
	
	int sum = 0;
	JLabel sumLabel = new JLabel("총 0원 입니다.");
	JCheckBox bob, guk, banchan;
	
	public Test() {
		setTitle("checkbox test");
		setSize(500,500);
		
		Container c = (Container) getContentPane();
		c.setLayout(null);
		
		bob = new JCheckBox("밥 (500원)");
		guk = new JCheckBox("국 (300원)");
		
		ImageIcon image = new ImageIcon("./images/banchan.jpg");
		ImageIcon sImage = new ImageIcon("./images/banchanChecked.jpg");
		banchan = new JCheckBox("600원", image);
		
		banchan.setSelectedIcon(sImage);
		MyItemListener itemListener = new MyItemListener();
		bob.addItemListener(itemListener);
		guk.addItemListener(itemListener);
		banchan.addItemListener(itemListener);
		
		bob.setSize(100,100);bob.setLocation(0,0);
		guk.setSize(100,100);guk.setLocation(100,0);
		banchan.setSize(200,200);banchan.setLocation(200,0);
		sumLabel.setSize(300, 50); sumLabel.setLocation(100, 250);
		c.add(bob);
		c.add(guk);
		c.add(banchan);
		c.add(sumLabel);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new Test();
	}
	
	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			if(e.getStateChange() == ItemEvent.SELECTED ) {
				JCheckBox cb = (JCheckBox) e.getSource();
				if (cb== bob) sum += 500;
				else if (cb== guk) sum += 300;
				else sum += 600;				
			}
			else {
				JCheckBox cb = (JCheckBox) e.getSource();
				if (cb== bob) sum -= 500;
				else if (cb== guk) sum -= 300;
				else sum -= 600;	
			}
			sumLabel.setText("총액은 "+sum+"원입니다.");
		}	
	}
}

```