<!DOCTYPE html>
<html>
<head>
    <title>CPU Scheduling Simulator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 30px;
            background-color: #f4f6f8;
        }

        h2 {
            text-align: center;
        }

        .container {
            max-width: 900px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0px 0px 10px #ccc;
        }

        input, select, button {
            padding: 8px;
            margin: 5px;
        }

        button {
            background-color: #007bff;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background-color: #0056b3;
        }

        table {
            border-collapse: collapse;
            width: 100%;
            margin-top: 15px;
        }

        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: center;
        }

        #ganttChart {
            margin-top: 20px;
            display: flex;
            align-items: center;
        }

        .gantt-block {
            padding: 20px;
            border: 1px solid black;
            background-color: #d9edf7;
            position: relative;
            text-align: center;
        }

        .time-label {
            position: absolute;
            bottom: -20px;
            left: 0;
        }

    </style>
</head>
<body>

<div class="container">
    <h2>CPU Scheduling Simulator</h2>

    <label>Process ID:</label>
    <input type="text" id="pid">

    <label>Arrival Time:</label>
    <input type="number" id="arrival">

    <label>Burst Time:</label>
    <input type="number" id="burst">

    <button onclick="addProcess()">Add Process</button>

    <br><br>

    <label>Select Algorithm:</label>
    <select id="algorithm">
        <option value="FCFS">FCFS</option>
        <option value="SJF">SJF (Non-Preemptive)</option>
    </select>

    <button onclick="simulate()">Simulate</button>

    <h3>Process Table</h3>
    <table id="processTable">
        <tr>
            <th>PID</th>
            <th>Arrival Time</th>
            <th>Burst Time</th>
        </tr>
    </table>

    <h3>Results</h3>
    <table id="resultTable"></table>

    <h3>Gantt Chart</h3>
    <div id="ganttChart"></div>

    <h3 id="avgWaiting"></h3>

</div>

<script>

let processes = [];

function addProcess() {
    let pid = document.getElementById("pid").value;
    let arrival = parseInt(document.getElementById("arrival").value);
    let burst = parseInt(document.getElementById("burst").value);

    if (!pid || isNaN(arrival) || isNaN(burst) || arrival < 0 || burst <= 0) {
        alert("Please enter valid inputs!");
        return;
    }

    processes.push({ pid, arrival, burst });

    let table = document.getElementById("processTable");
    let row = table.insertRow();
    row.insertCell(0).innerText = pid;
    row.insertCell(1).innerText = arrival;
    row.insertCell(2).innerText = burst;

    document.getElementById("pid").value = "";
    document.getElementById("arrival").value = "";
    document.getElementById("burst").value = "";
}

function simulate() {
    if (processes.length === 0) {
        alert("Add at least one process!");
        return;
    }

    let algo = document.getElementById("algorithm").value;

    let sorted = [...processes];

    if (algo === "FCFS") {
        sorted.sort((a, b) => a.arrival - b.arrival);
    } 
    else if (algo === "SJF") {
        sorted.sort((a, b) => a.arrival - b.arrival || a.burst - b.burst);
    }

    let time = 0;
    let totalWaiting = 0;

    let resultTable = document.getElementById("resultTable");
    resultTable.innerHTML = `
        <tr>
            <th>PID</th>
            <th>Arrival</th>
            <th>Burst</th>
            <th>Start</th>
            <th>Completion</th>
            <th>Waiting</th>
            <th>Turnaround</th>
        </tr>
    `;

    let gantt = document.getElementById("ganttChart");
    gantt.innerHTML = "";

    sorted.forEach(p => {

        if (time < p.arrival) {
            // CPU Idle
            let idleBlock = document.createElement("div");
            idleBlock.className = "gantt-block";
            idleBlock.style.width = (p.arrival - time) * 40 + "px";
            idleBlock.innerHTML = "Idle";
            gantt.appendChild(idleBlock);
            time = p.arrival;
        }

        let start = time;
        let completion = start + p.burst;
        let waiting = start - p.arrival;
        let turnaround = completion - p.arrival;

        totalWaiting += waiting;

        let row = resultTable.insertRow();
        row.insertCell(0).innerText = p.pid;
        row.insertCell(1).innerText = p.arrival;
        row.insertCell(2).innerText = p.burst;
        row.insertCell(3).innerText = start;
        row.insertCell(4).innerText = completion;
        row.insertCell(5).innerText = waiting;
        row.insertCell(6).innerText = turnaround;

        let block = document.createElement("div");
        block.className = "gantt-block";
        block.style.width = p.burst * 40 + "px";
        block.innerHTML = p.pid + "<div class='time-label'>" + start + "</div>";
        gantt.appendChild(block);

        time = completion;
    });

    let avgWaiting = totalWaiting / sorted.length;
    document.getElementById("avgWaiting").innerText =
        "Average Waiting Time: " + avgWaiting.toFixed(2);

}

</script>

</body>
</html>
