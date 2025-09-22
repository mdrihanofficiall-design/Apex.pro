<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Income Website</title>
<style>
    body { font-family: Arial, sans-serif; background: #f0f2f5; margin: 0; padding: 0; }
    .container { max-width: 500px; margin: 50px auto; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 0 10px #ccc; }
    h2 { text-align: center; }
    input, button { width: 100%; padding: 10px; margin: 10px 0; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #007bff; color: #fff; border: none; cursor: pointer; }
    button:hover { background: #0056b3; }
    .job, .withdraw { margin-top: 20px; }
</style>
</head>
<body>

<div class="container">
    <h2>রেজিস্ট্রেশন / লগইন</h2>
    <input type="text" id="emailPhone" placeholder="ইমেইল বা ফোন নম্বর">
    <input type="password" id="password" placeholder="পাসওয়ার্ড">
    <button onclick="registerLogin()">সাইন আপ / লগইন</button>
</div>

<div class="container job">
    <h2>মাই জব</h2>
    <p>নিচের কাজগুলি সম্পন্ন করুন এবং স্ক্রিনশট জমা দিন:</p>
    <form id="jobForm" onsubmit="submitJob(event)">
        <input type="text" placeholder="কাজের নাম লিখুন" required>
        <input type="file" accept="image/*" required>
        <button type="submit">জমা দিন</button>
    </form>
</div>

<div class="container withdraw">
    <h2>উইথড্রাল</h2>
    <p>বিকাশ/নগদ নাম্বার লিখুন:</p>
    <input type="text" id="bkashNumber" placeholder="বিকাশ নাম্বার">
    <button onclick="withdraw()">উইথড্রাল অনুরোধ করুন</button>
</div>

<script>
    function registerLogin() {
        let user = document.getElementById('emailPhone').value;
        let pass = document.getElementById('password').value;
        if(user && pass){
            alert('সাইন আপ / লগইন সফল হয়েছে! (ডেমো)');
        } else {
            alert('দয়া করে সমস্ত তথ্য পূরণ করুন।');
        }
    }

    function submitJob(event) {
        event.preventDefault();
        alert('কাজ জমা হয়েছে! অ্যাডমিন ভেরিফাই করার পর ইনকাম হবে। (ডেমো)');
        document.getElementById('jobForm').reset();
    }

    function withdraw() {
        let number = document.getElementById('bkashNumber').value;
        if(number){
            alert('উইথড্রাল রিকোয়েস্ট জমা হয়েছে! (ডেমো)');
        } else {
            alert('বিকাশ নাম্বার লিখুন।');
        }
    }
</script>

</body>
</html># Apex.pro
