```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class SwingAPIEx extends JFrame {
	Container contentPane;
	JButton b1;

	SwingAPIEx() {
		setTitle("Swing 공통 메소드 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		// "위치와 크기 정보" 버튼 생성
		b1 = new JButton("위치와 크기 정보");
		b1.addActionListener(new MyButtonListener());
		contentPane.add(b1);

		setSize(250, 200);
		setVisible(true);
	}

	class MyButtonListener implements ActionListener {

		@Override
		public void actionPerformed(ActionEvent e) {

			// 선택된 버튼 알아내기
			JButton b1 = (JButton) e.getSource();

			System.out.println("버튼의 위치와 크기");
			System.out.println("위치 =(" + b1.getX() + "," + b1.getY() + ")");
			System.out.println("크기 =(" + b1.getWidth() + "," + b1.getHeight() + ")");
			Point p = b1.getLocationOnScreen();
			System.out.println("스크린 좌표상에서의 컴포넌트 좌표 =(" + p.x + ", " + p.y + ")");

			// 부모 컨테이너의 주소를 알아 낸다.
			JPanel c = (JPanel) b1.getParent();
			System.out.println("컨텐트팬의 위치와 크기");
			System.out.println("위치 =(" + c.getX() + "," + c.getY() + ")");
			System.out.println("크기 =(" + c.getWidth() + "," + c.getHeight() + ")");
		}
	}

	public static void main(String[] args) {
		new SwingAPIEx();
	}
}
```
