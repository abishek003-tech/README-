<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Simple Interest Calculator</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    * {
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #f4f4f4;
    }

    .calculator {
      background: #ffffff;
      padding: 24px 28px;
      border-radius: 10px;
      width: 360px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    h1 {
      margin-top: 0;
      margin-bottom: 16px;
      font-size: 24px;
      text-align: center;
      color: #333333;
    }

    .field {
      margin-bottom: 14px;
    }

    label {
      display: block;
      margin-bottom: 4px;
      font-size: 14px;
      color: #444444;
    }

    input[type="number"] {
      width: 100%;
      padding: 8px 10px;
      border-radius: 4px;
      border: 1px solid #cccccc;
      font-size: 14px;
    }

    button {
      width: 100%;
      padding: 10px 0;
      border: none;
      border-radius: 4px;
      background: #007bff;
      color: white;
      font-size: 15px;
      cursor: pointer;
      margin-top: 6px;
    }

    button:hover {
      background: #0056b3;
    }

    .result {
      margin-top: 16px;
      padding: 10px;
      border-radius: 4px;
      background: #e9f5ff;
      color: #134074;
      font-size: 14px;
      min-height: 40px;
    }

    .error {
      color: #b00020;
      margin-top: 6px;
      font-size: 13px;
    }
  </style>
</head>
<body>
  <div class="calculator">
    <h1>Simple Interest Calculator</h1>

    <div class="field">
      <label for="principal">Principal Amount (₹)</label>
      <input type="number" id="principal" placeholder="Enter principal (e.g. 10000)" />
    </div>

    <div class="field">
      <label for="rate">Rate of Interest (% per year)</label>
      <input type="number" id="rate" step="0.01" placeholder="Enter rate (e.g. 7.5)" />
    </div>

    <div class="field">
      <label for="time">Time (years)</label>
      <input type="number" id="time" step="0.1" placeholder="Enter time in years (e.g. 3)" />
    </div>

    <button type="button" onclick="calculateInterest()">Calculate</button>

    <div id="error" class="error"></div>
    <div id="result" class="result"></div>
  </div>

  <script>
    function calculateInterest() {
      const principalInput = document.getElementById("principal");
      const rateInput = document.getElementById("rate");
      const timeInput = document.getElementById("time");
      const resultDiv = document.getElementById("result");
      const errorDiv = document.getElementById("error");

      const principal = parseFloat(principalInput.value);
      const rate = parseFloat(rateInput.value);
      const time = parseFloat(timeInput.value);

      errorDiv.textContent = "";
      resultDiv.textContent = "";

      if (isNaN(principal) || isNaN(rate) || isNaN(time)) {
        errorDiv.textContent = "Please enter valid numeric values in all fields.";
        return;
      }

      if (principal <= 0 || rate <= 0 || time <= 0) {
        errorDiv.textContent = "Principal, rate, and time must all be greater than zero.";
        return;
      }

      const simpleInterest = (principal * rate * time) / 100;
      const totalAmount = principal + simpleInterest;

      resultDiv.innerHTML =
        `Simple Interest: ₹${simpleInterest.toFixed(2)}<br>` +
        `Total Amount (Principal + Interest): ₹${totalAmount.toFixed(2)}`;
    }
  </script>
</body>
</html>
