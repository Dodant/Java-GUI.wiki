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