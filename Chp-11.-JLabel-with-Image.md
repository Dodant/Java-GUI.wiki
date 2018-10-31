### 이미지는 프로젝트 폴더에 옮겨놔야 한다. (이미지 형식은 jpg, png, gif)
```java

import javax.swing.*;
import java.awt.*;

public class LabelEx extends JFrame {
	Container contentPane;

	LabelEx() {
		setTitle("레이블 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		ImageIcon tigger = new ImageIcon("images/tigger.jpg");
		JLabel Label = new JLabel("사랑해요", tigger, SwingConstants.CENTER);
		contentPane.add(Label);

		setSize(400, 600);
		setVisible(true);
	}
	public static void main(String[] args) {
		new LabelEx();
	}
}
```
### JLabel은 출력만 할 뿐 리스너를 달 수 없다.