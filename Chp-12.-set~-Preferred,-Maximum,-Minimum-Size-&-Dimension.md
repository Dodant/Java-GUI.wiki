```java
import java.awt.*;
import javax.swing.*;
import javax.swing.border.LineBorder;

public class ComponentSizeEx extends JFrame {
	
	ComponentSizeEx() {
		setTitle("SetComponentSize Test");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		makeUI();
		setSize(700, 200);
		setVisible(true);
	}

	public void makeUI() {
		Container c = getContentPane();
		Box box = Box.createHorizontalBox();
		JLabel lb1 = new JLabel("Component1");
		JLabel lb2 = new JLabel("Component2");
		JLabel lb3 = new JLabel("Component3");
		
		Dimension defaultD = lb1.getPreferredSize();
		Dimension preferSize = new Dimension((int) (defaultD.width * 1.5) , 50);
		lb1.setPreferredSize(preferSize);
		lb2.setPreferredSize(defaultD);
		lb3.setPreferredSize(defaultD);
		lb1.setMaximumSize(preferSize);
		lb1.setMinimumSize(preferSize);
		
		Dimension maxsize = new Dimension(50, 50);
		maxsize.width = (int)(preferSize.width * 2);
		lb2.setMaximumSize(maxsize);
		lb3.setMaximumSize(maxsize);
		
		Dimension minsize = new Dimension(50, 50);
		minsize.width = (int)(preferSize.width * 0.5);
		lb2.setMinimumSize(minsize);
		lb3.setMinimumSize(minsize);
		
		lb1.setBorder(BorderFactory.createLineBorder(Color.black, 3));
		lb2.setBorder(new LineBorder(Color.RED, 3));
		lb3.setBorder(BorderFactory.createLineBorder(Color.black, 3));
		
		lb1.setBackground(Color.GREEN);
		lb2.setBackground(Color.GREEN);
		lb3.setBackground(Color.GREEN);
		lb1.setOpaque(true);
		lb2.setOpaque(true);
		lb3.setOpaque(true);
		
		box.add(lb1);
		box.add(Box.createHorizontalStrut(20));
		box.add(lb2);
		box.add(Box.createHorizontalStrut(20));
		box.add(lb3);
		c.add(box);
	}
	public static void main(String[] args) {
		new ComponentSizeEx();
	}
}

```
