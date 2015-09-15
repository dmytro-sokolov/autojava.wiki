##Задание

####Теория
Напиши в чём разница между перегрузкой (overload) и переопределением(override) методов.
http://java-course.ru/begin/override-overload/

####Практика
Реализуй метод который будет принимать значение и выводить йего в консоль(можеш назвать его printResult)
Используй перегрузку (overload) метода printResult() для того чтобы можно было передавать ему в параметры значения разных типов.

Использование объекта класса Calculator должно выглядеть так:
<pre><code>
Calculator calc = new Calculator();
calc.printResult(calc.getSum(4, 6));
calc.printResult(calc.getSquareRoot(25));
calc.printResult(calc.getSinus(25));
</code></pre>

##Ответ (ru)

####Теория
С override и overload разобрался. Override мы используем тогда, когда переделывает или переопределяем уже существующий метод. Обычно указвается аннотация @Override.
Method overloading используется, когда мы создаем метод с таким же именем, но с разными параметрами. Пример - printResult метод в классе Calculator

####Практика

##Ответ (en)

####Теория

####Практика