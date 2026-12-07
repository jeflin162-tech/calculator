# Ex.No:06 JavaScript Calculator
## Date:1/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .calculator {
            width: 320px;
            background-color: #222;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.4);
        }

        .display {
            background-color: #eee;
            color: #222;
            height: 90px;
            border-radius: 8px;
            margin-bottom: 15px;
            padding: 10px;
            text-align: right;
            overflow: hidden;
        }

        #input {
            font-size: 20px;
            min-height: 30px;
        }

        #result {
            font-size: 28px;
            font-weight: bold;
            margin-top: 8px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 60px;
            border: none;
            border-radius: 8px;
            font-size: 22px;
            cursor: pointer;
            background-color: #444;
            color: white;
        }

        button:hover {
            background-color: #666;
        }

        .operator {
            background-color: #ff9500;
        }

        .operator:hover {
            background-color: #e08500;
        }

        .clear {
            background-color: #e74c3c;
        }

        .delete {
            background-color: #3498db;
        }

        .equal {
            background-color: #27ae60;
            grid-column: span 2;
        }

        .equal:hover {
            background-color: #219150;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <div class="display">
            <div id="input">0</div>
            <div id="result">0</div>
        </div>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="delete" onclick="deleteNumber()">DEL</button>
            <button onclick="chooseOperator('/')">÷</button>
            <button class="operator" onclick="chooseOperator('*')">×</button>

            <button onclick="appendNumber('7')">7</button>
            <button onclick="appendNumber('8')">8</button>
            <button onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="chooseOperator('-')">−</button>

            <button onclick="appendNumber('4')">4</button>
            <button onclick="appendNumber('5')">5</button>
            <button onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="chooseOperator('+')">+</button>

            <button onclick="appendNumber('1')">1</button>
            <button onclick="appendNumber('2')">2</button>
            <button onclick="appendNumber('3')">3</button>
            <button onclick="appendNumber('.')">.</button>

            <button onclick="appendNumber('0')">0</button>
            <button class="equal" onclick="calculate()">=</button>

        </div>

    </div>

    <script>

        let currentInput = "";
        let previousInput = "";
        let operator = "";

        const inputDisplay = document.getElementById("input");
        const resultDisplay = document.getElementById("result");

        function updateDisplay() {
            inputDisplay.innerText = currentInput || "0";
        }

        function appendNumber(number) {

            if (currentInput === "Error") {
                currentInput = "";
                resultDisplay.innerText = "0";
            }

            if (number === "." && currentInput.includes(".")) {
                return;
            }

            if (number === "." && currentInput === "") {
                currentInput = "0";
            }

            currentInput += number;
            updateDisplay();
        }

        function chooseOperator(op) {

            if (currentInput === "" || currentInput === "Error") {
                return;
            }

            if (previousInput !== "" && currentInput !== "") {
                calculate();
            }

            previousInput = currentInput;
            operator = op;
            currentInput = "";

            inputDisplay.innerText = previousInput + " " + operator;
            resultDisplay.innerText = "";
        }

        function calculate() {

            if (previousInput === "" || currentInput === "" || operator === "") {
                return;
            }

            let num1 = parseFloat(previousInput);
            let num2 = parseFloat(currentInput);
            let answer;

            switch (operator) {

                case "+":
                    answer = num1 + num2;
                    break;

                case "-":
                    answer = num1 - num2;
                    break;

                case "*":
                    answer = num1 * num2;
                    break;

                case "/":
                    if (num2 === 0) {
                        currentInput = "Error";
                        inputDisplay.innerText = "Error";
                        resultDisplay.innerText = "Cannot divide by zero";
                        previousInput = "";
                        operator = "";
                        return;
                    }

                    answer = num1 / num2;
                    break;
            }

            answer = Number(answer.toFixed(10));

            resultDisplay.innerText = "= " + answer;

            inputDisplay.innerText =
                previousInput + " " + operator + " " + currentInput;

            currentInput = answer.toString();
            previousInput = "";
            operator = "";
        }

        function clearDisplay() {
            currentInput = "";
            previousInput = "";
            operator = "";

            inputDisplay.innerText = "0";
            resultDisplay.innerText = "0";
        }

        function deleteNumber() {

            if (currentInput === "Error") {
                clearDisplay();
                return;
            }

            currentInput = currentInput.slice(0, -1);
            updateDisplay();
        }

    </script>

</body>
</html>
```

## OUTPUT
<img width="1292" height="890" alt="Screenshot 2026-12-07 123703" src="https://github.com/user-attachments/assets/93c0fe1e-7775-4c64-a2c7-096a15302428" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
