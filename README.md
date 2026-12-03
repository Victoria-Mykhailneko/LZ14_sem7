#Лабораторна робота №14: Реалізація стеку
**Виконала:** студентка групи 4 СОМ Вікторія Михайленко (Варіант №9)

**Мета:** ознайомитись з поняттям стек, навчитись створювати програми для
реалізації стеку

##  Завдання.
**Завдання:** <img width="440" height="21" alt="image" src="https://github.com/user-attachments/assets/55d648a9-175c-4c95-99b6-e9569e21eced" />

### 💻 Код програми:
```cpp
#pragma once
#include <cstdlib>
#include <ctime>

namespace LZ14sem7 {

	using namespace System;
	using namespace System::ComponentModel;
	using namespace System::Collections;
	using namespace System::Windows::Forms;
	using namespace System::Data;
	using namespace System::Drawing;

	/// <summary>
	/// Summary for MyForm
	/// </summary>
	public ref class MyForm : public System::Windows::Forms::Form
	{
	public:
		MyForm(void)
		{
			InitializeComponent();
			srand(static_cast<unsigned int>(time(0)));
			//
			//TODO: Add the constructor code here
			//
		}

	protected:
		/// <summary>
		/// Clean up any resources being used.
		/// </summary>
		~MyForm()
		{
			if (components)
			{
				delete components;
			}
		}
	private: System::Windows::Forms::Label^ label1;
	private: System::Windows::Forms::Label^ label2;
	private: System::Windows::Forms::TextBox^ textBox1;
	private: System::Windows::Forms::ListBox^ listBox1;
	private: System::Windows::Forms::Button^ button1;
	private: System::Windows::Forms::Button^ button2;
	private: System::Windows::Forms::Button^ button3;
	private: System::Collections::Generic::Stack<int> myStack1;
	protected:

	private:
		/// <summary>
		/// Required designer variable.
		/// </summary>
		System::ComponentModel::Container ^components;

#pragma region Windows Form Designer generated code
		/// <summary>
		/// Required method for Designer support - do not modify
		/// the contents of this method with the code editor.
		/// </summary>
		void InitializeComponent(void)
		{
			this->label1 = (gcnew System::Windows::Forms::Label());
			this->label2 = (gcnew System::Windows::Forms::Label());
			this->textBox1 = (gcnew System::Windows::Forms::TextBox());
			this->listBox1 = (gcnew System::Windows::Forms::ListBox());
			this->button1 = (gcnew System::Windows::Forms::Button());
			this->button2 = (gcnew System::Windows::Forms::Button());
			this->button3 = (gcnew System::Windows::Forms::Button());
			this->SuspendLayout();
			// 
			// label1
			// 
			this->label1->AutoSize = true;
			this->label1->BackColor = System::Drawing::Color::PowderBlue;
			this->label1->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 12));
			this->label1->Location = System::Drawing::Point(12, 57);
			this->label1->Name = L"label1";
			this->label1->Size = System::Drawing::Size(932, 29);
			this->label1->TabIndex = 0;
			this->label1->Text = L"Завдання 9. Створити стек цілих чисел. Знайти суму від’ємних елементів стеку";
			// 
			// label2
			// 
			this->label2->AutoSize = true;
			this->label2->BackColor = System::Drawing::Color::PowderBlue;
			this->label2->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 10));
			this->label2->Location = System::Drawing::Point(78, 173);
			this->label2->Name = L"label2";
			this->label2->Size = System::Drawing::Size(211, 25);
			this->label2->TabIndex = 1;
			this->label2->Text = L"Введіть розмір стека";
			// 
			// textBox1
			// 
			this->textBox1->Location = System::Drawing::Point(314, 172);
			this->textBox1->Name = L"textBox1";
			this->textBox1->Size = System::Drawing::Size(100, 26);
			this->textBox1->TabIndex = 2;
			// 
			// listBox1
			// 
			this->listBox1->FormattingEnabled = true;
			this->listBox1->ItemHeight = 20;
			this->listBox1->Location = System::Drawing::Point(131, 318);
			this->listBox1->Name = L"listBox1";
			this->listBox1->Size = System::Drawing::Size(241, 304);
			this->listBox1->TabIndex = 3;
			// 
			// button1
			// 
			this->button1->BackColor = System::Drawing::Color::DeepSkyBlue;
			this->button1->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 12));
			this->button1->Location = System::Drawing::Point(546, 250);
			this->button1->Name = L"button1";
			this->button1->Size = System::Drawing::Size(283, 91);
			this->button1->TabIndex = 4;
			this->button1->Text = L"Додати елементи до списку";
			this->button1->UseVisualStyleBackColor = false;
			this->button1->Click += gcnew System::EventHandler(this, &MyForm::button1_Click);
			// 
			// button2
			// 
			this->button2->BackColor = System::Drawing::Color::DeepSkyBlue;
			this->button2->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 12));
			this->button2->Location = System::Drawing::Point(546, 406);
			this->button2->Name = L"button2";
			this->button2->Size = System::Drawing::Size(283, 90);
			this->button2->TabIndex = 5;
			this->button2->Text = L"Видалити елементи";
			this->button2->UseVisualStyleBackColor = false;
			this->button2->Click += gcnew System::EventHandler(this, &MyForm::button2_Click);
			// 
			// button3
			// 
			this->button3->BackColor = System::Drawing::Color::DeepSkyBlue;
			this->button3->Font = (gcnew System::Drawing::Font(L"Microsoft Sans Serif", 12));
			this->button3->Location = System::Drawing::Point(546, 565);
			this->button3->Name = L"button3";
			this->button3->Size = System::Drawing::Size(283, 88);
			this->button3->TabIndex = 6;
			this->button3->Text = L"Обчислити";
			this->button3->UseVisualStyleBackColor = false;
			this->button3->Click += gcnew System::EventHandler(this, &MyForm::button3_Click);
			// 
			// MyForm
			// 
			this->AutoScaleDimensions = System::Drawing::SizeF(9, 20);
			this->AutoScaleMode = System::Windows::Forms::AutoScaleMode::Font;
			this->ClientSize = System::Drawing::Size(958, 781);
			this->Controls->Add(this->button3);
			this->Controls->Add(this->button2);
			this->Controls->Add(this->button1);
			this->Controls->Add(this->listBox1);
			this->Controls->Add(this->textBox1);
			this->Controls->Add(this->label2);
			this->Controls->Add(this->label1);
			this->Name = L"MyForm";
			this->Text = L"MyForm";
			this->ResumeLayout(false);
			this->PerformLayout();

		}
#pragma endregion
	private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
		int size;
		if (!Int32::TryParse(textBox1->Text, size) || size <= 0) {
			MessageBox::Show("Введіть коректний додатний розмір стека!");
			return;
		}
		if (size > 100) {
			MessageBox::Show("Розмір стека не може перевищувати 100 для унікальних чисел у діапазоні [-50; 49]!");
			return;
		}

		if (myStack1.Count == 0) {
			listBox1->Items->Clear();
		}

		if (myStack1.Count < size) {
			int randomValue;
			do {
				randomValue = rand() % 100 - 50; 
			} while (myStack1.Contains(randomValue));

			myStack1.Push(randomValue);
			listBox1->Items->Insert(0, randomValue.ToString()); 
		}
		else {
			MessageBox::Show("Досягнуто ліміт чисел");
		}
	}
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
	if (myStack1.Count > 0) {
		myStack1.Pop(); 
		listBox1->Items->Clear();
		for each (int value in myStack1) {
			listBox1->Items->Add(value.ToString());
		}
	}

	if (myStack1.Count == 0) {
		listBox1->Items->Clear();
		listBox1->Items->Add("Стек порожній");
	}
}
private: System::Void button3_Click(System::Object^ sender, System::EventArgs^ e) {
	if (myStack1.Count == 0) {
		MessageBox::Show("Стек порожній! Сума від'ємних елементів: 0");
		return;
	}

	int sum = 0;
	for each (int value in myStack1) {
		if (value < 0) {
			sum += value;
		}
	}
	MessageBox::Show("Сума від'ємних елементів стеку: " + sum.ToString());
}
};
}

```

**Результат:**
<img width="480" height="518" alt="image" src="https://github.com/user-attachments/assets/08382d15-be72-493e-8381-192f7680b490" />

**Висновок:** Під час виконання лабораторної роботи я реалізувала програму на C++/CLI (Windows Forms), яка 
заповнює стек випадковими цілими числами, коректно вилучає елемент з його голови через Pop() з оновленням списку 
та обчислює суму від’ємних значень. Використання перевірки Contains() і властивості Count запобігає 
дублюванню елементів і підтримує узгодженість стану стека з інтерфейсом після кожного додавання чи видалення.
