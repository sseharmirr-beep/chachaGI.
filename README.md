<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>KaamWala – On-Demand Home Services</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background: #f7f7f7;
    }
    header {
      background: #2e86de;
      color: white;
      padding: 1rem 2rem;
      text-align: center;
    }
    section {
      padding: 2rem;
      max-width: 800px;
      margin: auto;
    }
    h2 {
      color: #2e86de;
    }
    form {
      background: white;
      padding: 1rem;
      border-radius: 5px;
      box-shadow: 0 0 10px #ccc;
      margin-bottom: 2rem;
    }
    input, select, textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 4px;
      border: 1px solid #ccc;
    }
    button {
      background: #2e86de;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
    footer {
      background: #2e86de;
      color: white;
      text-align: center;
      padding: 1rem;
    }
  </style>
</head>
<body>

<header>
  <h1>KaamWala</h1>
  <p>Reliable Home Services at Your Fingertips</p>
</header>

<section>
  <h2>👷‍♂️ Worker Registration</h2>
  <form name="workerForm" onsubmit="submitWorker(event)">
    <input type="text" name="fullName" placeholder="Full Name" required />
    <input type="text" name="cnic" placeholder="CNIC Number" required />
    <input type="text" name="phone" placeholder="Phone Number" required />
    <input type="text" name="city" placeholder="City / Area" required />
    <select name="skill" required>
      <option value="">Select Skill</option>
      <option value="Electrician">Electrician</option>
      <option value="Plumber">Plumber</option>
      <option value="AC Technician">AC Technician</option>
      <option value="Beautician">Beautician</option>
    </select>
    <textarea name="experience" placeholder="Work Experience (optional)"></textarea>
    <button type="submit">Register as Worker</button>
  </form>

  <h2>🧰 Book a Service</h2>
  <form name="bookingForm" onsubmit="submitBooking(event)">
    <input type="text" name="customerName" placeholder="Your Name" required />
    <input type="text" name="customerPhone" placeholder="Phone Number" required />
    <input type="text" name="location" placeholder="Location / Area" required />
    <select name="service" required>
      <option value="">Select Service</option>
      <option value="Electrician">Electrician</option>
      <option value="Plumber">Plumber</option>
      <option value="AC Technician">AC Technician</option>
      <option value="Beautician">Beautician</option>
    </select>
    <textarea name="details" placeholder="Describe your issue"></textarea>
    <button type="submit">Request Service</button>
  </form>
</section>

<footer>
  <p>Contact us on WhatsApp: <a style="color:white;" href="https://wa.me/923001234567" target="_blank">0300-1234567</a></p>
  <p>© 2025 KaamWala. All rights reserved.</p>
</footer>

<script>
  function submitWorker(event) {
    event.preventDefault();
    alert("Thank you! Worker registration submitted.");
    event.target.reset();
  }

  function submitBooking(event) {
    event.preventDefault();
    alert("Thank you! Your service request has been received.");
    event.target.reset();
  }
</script>

</body>
</html>
