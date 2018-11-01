### JCheckBox에 비해 ButtonGroup에서 한가지만 선택 가능
```java
import java.awt.*;
import javax.swing.*;

public class RadioButtonEx extends JFrame {
	public RadioButtonEx() {
		setTitle("라디오버튼 만들기 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		Container container = getContentPane();
		container.setLayout(new FlowLayout());

		ImageIcon cherryIcon = new ImageIcon("cherry.jpg");
		ImageIcon selectedCherryIcon = new ImageIcon("selectedCherry.jpg");

		ButtonGroup group = new ButtonGroup();

		JRadioButton apple = new JRadioButton("사과");
		JRadioButton pear = new JRadioButton("배", true);
		JRadioButton cherry = new JRadioButton("체리", cherryIcon);

		cherry.setBorderPainted(true);
		cherry.setSelectedIcon(selectedCherryIcon);

		group.add(apple);
		group.add(pear);
		group.add(cherry);

		container.add(apple);
		container.add(pear);
		container.add(cherry);

		setSize(250, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new RadioButtonEx();
	}
}
```

### JRadioButton w/ Images
```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class RadioButtonItemEventEx extends JFrame {
	private JRadioButton[] radio = new JRadioButton[3];
	private String[] text = { "사과", "배", "체리" };
	private ImageIcon[] image = { 
			new ImageIcon("images/apple.jpg"), 
			new ImageIcon("images/pear.jpg"), 
			new ImageIcon("images/cherry.jpg") };
	private JLabel imageLabel = new JLabel();

	public RadioButtonItemEventEx() {
		setTitle("라디오버튼 Item Event 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		Container container = getContentPane();
		container.setLayout(new BorderLayout());

		JPanel radioPanel = new JPanel();
		radioPanel.setBackground(Color.GRAY);

		ButtonGroup group = new ButtonGroup();
		for (int i = 0; i < radio.length; i++) {
			radio[i] = new JRadioButton(text[i]);
			group.add(radio[i]);
			radioPanel.add(radio[i]);
			radio[i].addItemListener(new MyItemListener());
		}
		radio[2].setSelected(true);
		container.add(radioPanel, BorderLayout.NORTH);
		container.add(imageLabel, BorderLayout.CENTER);
		imageLabel.setHorizontalAlignment(SwingConstants.CENTER);
		setSize(250, 200);
		setVisible(true);
	}

	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			if (e.getStateChange() == ItemEvent.DESELECTED) return;
			if (radio[0].isSelected()) imageLabel.setIcon(image[0]);
			else if (radio[1].isSelected()) imageLabel.setIcon(image[1]);
			else imageLabel.setIcon(image[2]);
		}
	}

	public static void main(String[] args) {
		new RadioButtonItemEventEx();
	}
}
```