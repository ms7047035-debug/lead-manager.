# lead-manager.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Customer Management</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f4f6f8;
    margin: 0;
    padding: 10px;
}
.container {
    max-width: 420px;
    margin: auto;
    background: #fff;
    padding: 15px;
    border-radius: 10px;
}
h2 {
    text-align: center;
}
input, select, button {
    width: 100%;
    padding: 10px;
    margin: 6px 0;
    border-radius: 6px;
    border: 1px solid #ccc;
}
button {
    background: #007bff;
    color: #fff;
    border: none;
    font-size: 16px;
}
.customer {
    background: #eef2f5;
    padding: 10px;
    margin-top: 10px;
    border-radius: 6px;
}
.label {
    font-weight: bold;
}
</style>
</head>

<body>

<div class="container">
<h2>Customer Management</h2>

<input id="name" placeholder="Customer Name">
<input id="product" placeholder="Product Name">
<input id="date" type="date">
<input id="time" type="time">
<input id="address" placeholder="Meeting Address">
<input id="reminder" type="date">

<select id="converted">
    <option value="No">Converted? No</option>
    <option value="Yes">Converted? Yes</option>
</select>

<button onclick="saveCustomer()">Save Customer</button>

<div id="list"></div>
</div>

<script>
function saveCustomer() {
    let customers = JSON.parse(localStorage.getItem("customers")) || [];

    let customer = {
        name: name.value,
        product: product.value,
        date: date.value,
        time: time.value,
        address: address.value,
        reminder: reminder.value,
        converted: converted.value
    };

    customers.push(customer);
    localStorage.setItem("customers", JSON.stringify(customers));
    showCustomers();
}

function showCustomers() {
    let customers = JSON.parse(localStorage.getItem("customers")) || [];
    list.innerHTML = "";

    customers.forEach(c => {
        list.innerHTML += `
        <div class="customer">
            <div><span class="label">Name:</span> ${c.name}</div>
            <div><span class="label">Product:</span> ${c.product}</div>
            <div><span class="label">Meeting:</span> ${c.date} ${c.time}</div>
            <div><span class="label">Address:</span> ${c.address}</div>
            <div><span class="label">Reminder:</span> ${c.reminder}</div>
            <div><span class="label">Converted:</span> ${c.converted}</div>
        </div>`;
    });
}

showCustomers();
</script>

</body>
</html>
