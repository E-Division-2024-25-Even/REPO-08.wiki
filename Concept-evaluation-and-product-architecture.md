****_____**Concept evaluation**_____****

`<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Team 8 Pugh Chart</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    h2 {
      color: red;
    }
    .section-title {
      color: orange;
      font-size: 18px;
      font-weight: bold;
      margin-top: 20px;
    }
    table {
      border-collapse: collapse;
      width: 100%;
      margin-bottom: 30px;
    }
    th, td {
      border: 1px solid #555;
      padding: 8px;
      text-align: center;
    }
    th {
      background-color: #fdd835;
    }
    .highlight {
      background-color: #fff2cc;
    }
    .score-plus {
      background-color: #d9ead3;
    }
    .score-minus {
      background-color: #d9ead3;
    }
    .total-row {
      background-color: #f4cccc;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <h2>TEAM Number - 8</h2>

  <div class="section-title">Task 1 - Assign weights to the objectives</div>
  <table>
    <tr>
      <th>Objectives</th>
      <th>Weights</th>
    </tr>
    <tr><td>Processing the data</td><td>8</td></tr>
    <tr><td>Ease of use</td><td>7</td></tr>
    <tr><td>Energy efficiency</td><td>5</td></tr>
    <tr><td>Use of standard parts</td><td>6</td></tr>
    <tr><td>Affordability</td><td>6</td></tr>
  </table>

  <div class="section-title">Task 2 : Write Pugh chart for the 4 alternative designs shown in figures</div>
  <table>
    <tr>
      <th>Design Objectives</th>
      <th>Weights</th>
      <th>Design 1</th>
      <th>Design 2</th>
      <th>Design 3</th>
      <th>Design 4</th>
    </tr>
    <tr class="highlight">
      <td>Processing Speed</td><td>8</td><td>Datum</td><td>+</td><td>++</td><td></td>
    </tr>
    <tr class="highlight">
      <td>Ease of use</td><td>7</td><td>Datum</td><td>+</td><td></td><td></td>
    </tr>
    <tr class="highlight">
      <td>Energy Efficiency</td><td>5</td><td>Datum</td><td>-</td><td></td><td></td>
    </tr>
    <tr class="highlight">
      <td>Use of standard parts</td><td>6</td><td>Datum</td><td></td><td>++</td><td></td>
    </tr>
    <tr class="highlight">
      <td>Affordability</td><td>6</td><td>Datum</td><td>-</td><td>+</td><td></td>
    </tr>
    <tr class="score-plus">
      <td colspan="2">Score (+)</td><td>0</td><td>20</td><td>32</td><td></td>
    </tr>
    <tr class="score-minus">
      <td colspan="2">Score (-)</td><td>0</td><td>11</td><td>5</td><td></td>
    </tr>
    <tr class="total-row">
      <td colspan="2">Total</td><td>0</td><td>9</td><td>27</td><td></td>
    </tr>
  </table>

</body>
</html>
`
_****Product Architecture****_

![image](https://github.com/user-attachments/assets/d3550e8b-d3c9-40b7-8c3a-36d56c8298aa)

_****Justification for the scores given****_

`<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Task 3 - Justification for Scores</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    h2 {
      text-align: center;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }
    th, td {
      border: 1px solid #333;
      padding: 8px;
      text-align: left;
    }
    th {
      background-color: #ccc;
    }
    em {
      font-style: italic;
    }
  </style>
</head>
<body>

<h2>Task 3 : Justification for the scores given</h2>

<table>
  <tr>
    <th>Design No.</th>
    <th>Objective</th>
    <th>Score Allocated</th>
    <th>Justification for the <em>Score</em></th>
  </tr>

  <!-- Design 1 -->
  <tr><td rowspan="5">1</td><td>Processing Speed</td><td>0</td><td>Datum</td></tr>
  <tr><td>Ease of Use</td><td>0</td><td>Datum</td></tr>
  <tr><td>Energy Efficiency</td><td>0</td><td>Datum</td></tr>
  <tr><td>Use of Standard Parts</td><td>0</td><td>Datum</td></tr>
  <tr><td>Affordability</td><td>0</td><td>Datum</td></tr>

  <!-- Design 2 -->
  <tr><td rowspan="5">2</td><td>Processing Speed</td><td>9</td><td>Slower (takes more time to reach target position due to mechanical lag)</td></tr>
  <tr><td>Ease of Use</td><td>7</td><td>Intuitive controls make it easy to operate.</td></tr>
  <tr><td>Energy Efficiency</td><td>-5</td><td>Low – mechanical losses due to gears; no optimized power usage</td></tr>
  <tr><td>Use of Standard Parts</td><td>6</td><td>Mostly uses standardised, easy-to-replace parts.</td></tr>
  <tr><td>Affordability</td><td>-6</td><td>Extra components increase production costs.</td></tr>

  <!-- Design 3 -->
  <tr><td rowspan="5">3</td><td>Processing Speed</td><td>18</td><td>Fast – immediate response due to built-in control circuit</td></tr>
  <tr><td>Ease of Use</td><td>7</td><td>Enhanced control interface, making it more intuitive to operate.</td></tr>
  <tr><td>Energy Efficiency</td><td>-5</td><td>High – optimized power usage with internal control circuit</td></tr>
  <tr><td>Use of Standard Parts</td><td>12</td><td>Uses highly standardized components, improving repairability.</td></tr>
  <tr><td>Affordability</td><td>6</td><td>Optimized material costs without compromising quality.</td></tr>
</table>

</body>
</html>
`
