```java
import java.awt.*;
import javax.swing.*;
import javax.swing.border.LineBorder;

public class ComponentSizeEx extends JFrame {	
	ComponentSizeEx() {
		setTitle("SetComponentSize Test");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		makeUI();
		setSize(800, 300);
		pack();
		setVisible(true);
	}

	public void makeUI() {
		Container c = getContentPane();		
//		c.setLayout(new FlowLayout());
		
		Box box = Box.createHorizontalBox();		
//		box.setBorder(new LineBorder(Color.RED, 3));
		
		JLabel j1 = new JLabel("Component1");
		j1.setBackground(Color.GREEN);
		j1.setOpaque(true);
		j1.setBorder(new LineBorder(Color.BLACK, 3));
		JLabel j2 = new JLabel("Component2");
		j2.setBackground(Color.GREEN);
		j2.setOpaque(true);
		j2.setBorder(new LineBorder(Color.BLACK, 3));
		JLabel j3 = new JLabel("Component3");
		j3.setBackground(Color.GREEN);	//JLabel 색
		j3.setOpaque(true);
		j3.setBorder(new LineBorder(Color.BLACK, 3));	//JLabel 테두리
		
		Dimension defaultD = j1.getPreferredSize();	
		Dimension preferredsize = new Dimension();
		preferredsize.width = (int) (defaultD.width * 1.5);	//width는 int 타입	
		preferredsize.height = (int) (defaultD.height);
		j1.setPreferredSize(preferredsize);		
		j1.setMaximumSize(preferredsize);
		j1.setMinimumSize(preferredsize);
		j2.setPreferredSize(defaultD);	
		j3.setPreferredSize(defaultD);	
		
		Dimension maxsize = new Dimension();
		maxsize.width = (int) (preferredsize.width * 2);
		maxsize.height = (int) (defaultD.height);
		j2.setMaximumSize(maxsize);
		j3.setMaximumSize(maxsize);
		
		Dimension minsize = new Dimension();
		minsize.width = (int) (preferredsize.width * 0.5);
		minsize.height = (int) (defaultD.height);
		j2.setMinimumSize(minsize);
		j3.setMinimumSize(minsize);		
		
		box.add(j1);
		box.add(Box.createHorizontalStrut(10));
		box.add(j2);
		box.add(Box.createHorizontalStrut(10));
		box.add(j3);		
		
		c.add(box);		
	}
	
	public static void main(String[] args) {
		new ComponentSizeEx();
	}
}
```