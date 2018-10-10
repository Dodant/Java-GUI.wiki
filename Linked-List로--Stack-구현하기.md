```cpp
#include <iostream>
using namespace std;

class Node{
public:
	int top;
	Node* tail;
	Node(int t);
};
Node::Node(int top) {
	this->top = top;
}

class Stack {
public:
	Node* topNode;
	Stack();
	Stack(int data);
	Stack(Stack& st) {};
	~Stack();
	void push(int a);
	int pop();
	int peek();
};

Stack::Stack() {
	this->topNode = NULL;
}

Stack::Stack(int data) {
	this->topNode = NULL;
	this->topNode->top = data;
}

Stack::~Stack() {
	Node* top = this->topNode;
	while (top) {
		Node* old = top;
		top = top->tail;
		delete old;
	}
}

void Stack::push(int data) {
	if (this->topNode == NULL) {
		this->topNode = new Node(data);
	}
	else {
		Node* old = this->topNode;
		this->topNode = new Node(data);
		this->topNode->tail = old;
	}
}

int Stack::pop() {
	int data = this->topNode->top;
//	delete this->topNode;
	this->topNode = this->topNode->tail;
	return data;
}

int Stack::peek() {
	int data = this->topNode->top;
	return data;
}

int main() {
	Stack stack;
	stack.push(5);
	stack.push(6);
	stack.push(9);

	cout << stack.peek() << endl;
	cout << stack.pop() << endl;
	cout << stack.pop() << endl;

	stack.push(10);
	cout << stack.pop() << endl;
}
```