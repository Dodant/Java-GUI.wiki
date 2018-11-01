```java
import javax.swing.*;
import java.awt.*;

public class JButton_ex extends JFrame{
	public JButton_ex() {
		setTitle("이미지 버튼예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		ImageIcon normalIcon = new ImageIcon("images/normalIcon.gif");
		ImageIcon rolloverIcon = new ImageIcon("images/rolloverIcon.gif");
		ImageIcon pressedIcon = new ImageIcon("images/pressedIcon.gif");
		
		JButton btn = new JButton("call~~");
		btn.setIcon(normalIcon);
		btn.setPressedIcon(pressedIcon);
		btn.setRolloverIcon(rolloverIcon);
		c.add(btn);
		
		setSize(300,150);
		setVisible(true);
		
	}
	public static void main(String[] args) {
		new JButton_ex();
	}
}
```
### 이미지 3개를 설정하고 JButton에 추가한다.
`btn.setIcon()`, `btn.setPressedIcon()`,`btn.setRolloverIcon()`