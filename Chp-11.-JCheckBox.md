### JcheckBox는 선택과 비선택 두가지 상태만 가진다
```java
import javax.swing.*;
import java.awt.*;

public class CheckBoxEx extends JFrame {
	Container contentPane;

	CheckBoxEx() {
		setTitle("CheckBox Example");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		// 현재의 작업 경로를 출력
		// System.out.println(System.getProperty("user.dir"));

		// 이미지 체크박스를 만들기 위해 2개의 이미지 객체 생성
		ImageIcon cherryIcon = new ImageIcon("images/cherry.jpg"); // 보통 이미지
		ImageIcon selectedCherryIcon = new ImageIcon("images/selectedCherry.jpg"); // 선택 상태를 표시하는 이미지

		// 3개의 JCheckBox 컴포넌트 생성
		JCheckBox apple = new JCheckBox("사과");
		JCheckBox pear = new JCheckBox("배", true);
		JCheckBox cherry = new JCheckBox("체리", cherryIcon);

		// Image의 외곽선이 보이도록 설정
		cherry.setBorderPainted(true);
		cherry.setSelectedIcon(selectedCherryIcon);

		contentPane.add(apple);
		contentPane.add(pear);
		contentPane.add(cherry);

		setSize(250, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new CheckBoxEx();
	}
}
```

## ItemListener를 사용
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class CheckBoxItemEventEx extends JFrame {
	Container contentPane;
	JCheckBox fruits[] = new JCheckBox[3];
	String names[] = { "사과", "배", "체리" };
	JLabel sumLabel;
	int sum = 0;

	CheckBoxItemEventEx() {
		setTitle("ItemListener Ex");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());
		contentPane.add(new JLabel("사과 100원, 배 500원, 체리 20000원"));

		for (int i = 0; i < 3; i++) {
			fruits[i] = new JCheckBox(names[i]);
			fruits[i].setBorderPainted(true);
			contentPane.add(fruits[i]);
			fruits[i].addItemListener(new MyItemListener());
		}

		sumLabel = new JLabel("현재 0원 입니다.");
		contentPane.add(sumLabel);

		setSize(250, 200);
		setVisible(true);
	}

	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			int selected = 1;
			
			if (e.getStateChange() == ItemEvent.SELECTED) selected = 1;
			else selected = -1;

			if (e.getItem() == fruits[0]) sum = sum + selected * 100;
			else if (e.getItem() == fruits[1]) sum = sum + selected * 500;
			else sum = sum + selected * 20000;
			sumLabel.setText("현재 " + sum + "원 입니다.");
		}
	}
	public static void main(String args[]) {
		new CheckBoxItemEventEx();
	}
}
```