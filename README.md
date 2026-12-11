<!DOCTYPE html>
<html>
<head>
<title>Blood Donation Portal</title>

<style>
body {
    font-family: Arial;
    background-color: #fff0f3;
    margin: 0;
}

header {
    
    background-color: #c62828;
    color: white;
    text-align: center;
    padding: 15px;
}

nav {
    background-color: white;
    text-align: center;
    padding: 15px;
}

nav a {
    color: #c62828;
    margin: 10px;
    text-decoration: none;
    font-weight: bold;
}

section {
    background: white;
    margin: 20px;
    padding: 20px;
    border-radius: 10px;
}

h2 {
    color: #c62828;
}

img {
    width: 200px;
    height: 150px;
    object-fit: cover;
    border-radius: 10px;
}

input, select {
    width: 95%;
    padding: 10px;
    margin: 8px 0;
    border: 1px solid pink;
    border-radius: 5px;
}

button {
    background-color: #c62828;
    color: white;
    padding: 12px;
    border: none;
    width: 100%;
    border-radius: 5px;
}

footer {
    text-align: center;
    padding: 15px;
    color: gray;
}
</style>
</head>

<body>

<header>
<h2 style="color:white">Blood Donation Portal</h2>
</header>

<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#requirements">Requirements</a>
<a href="#contact">Contact Us</a>
<a href="#register">Register</a>
</nav>

<section id="home">
<h2>Donate Blood, Save Lives</h2>

<img src="blood-donation.jpg"
alt="Blood Donation Image">

<p>One donation can save up to three lives.
Register as a donor today!</p>
</section>

<section id="about">
<h2>About Us</h2>
<p>The Blood Donation Portal connects people
who want to donate blood with those who need it.
It helps patients find donors quickly.</p>
</section>

<section id="requirements">
<h2>Requirements to Donate</h2>
<ul>
<li>Age between 18 and 65 years</li>
<li>Weight at least 45 kg</li>
<li>Healthy and free from fever</li>
<li>At least 3 months gap since last donation</li>
<li>Haemoglobin level of 12.5 g/dL or more</li>
</ul>
</section>

<section>
<h3>Did You Know?</h3>
<ul>
<li>One donation can save up to three lives.</li>
<li>Donating takes about 10 to 15 minutes.</li>
<li>Your body replaces donated blood.</li>
</ul>
</section>

<section id="contact">
<h2>Contact Us</h2>
<p>Phone: 9699760896</p>
<p>Email: bloodportal@example.com</p>
<p>Address: Shri Sant Gajanan Maharaj
College of Engineering, Shegaon</p>
</section>

<section id="register">
<h2>Register as a Blood Donor</h2>

<form onsubmit="return submitForm()">

<label>Full Name</label>
<input type="text" placeholder="Enter your name" required>

<label>Phone Number</label>
<input type="tel" placeholder="Enter mobile number"
pattern="[0-9]{10}" required>

<label>Age</label>
<input type="number" min="18" max="65" required>

<label>Blood Group</label>
<select required>
<option value="">Select</option>
<option>A+</option>
<option>A-</option>
<option>B+</option>
<option>B-</option>
<option>O+</option>
<option>O-</option>
<option>AB+</option>
<option>AB-</option>
</select>

<label>Email</label>
<input type="email" placeholder="Enter email" required>

<label>Weight (kg)</label>
<input type="number" placeholder="Enter weight" required>

<label>Height (cm)</label>
<input type="number" placeholder="Enter height" required>

<p>Donated blood before?</p>
<input type="radio" name="donate" value="Yes" required> Yes
<input type="radio" name="donate" value="No"> No

<p>Interested in donation certificate?</p>
<input type="radio" name="certificate" value="Yes" required> Yes
<input type="radio" name="certificate" value="No"> No

<br><br>
<button type="submit">Submit</button>

</form>
</section>

<footer>
Blood Donation Portal - College Mini Project
</footer>

<script>
function submitForm() {
    alert("Registration Successful!");
    return false;
}
</script>

</body>
</html>
