# index.html  
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: linear-gradient(to right, #ff9a9e, #fad0c4);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: Arial, sans-serif;
    text-align: center;
}

.container {
    color: white;
}

button {
    padding: 15px 30px;
    font-size: 18px;
    border: none;
    border-radius: 25px;
    background: #ff4b5c;
    color: white;
    cursor: pointer;
}

.bouquet {
    font-size: 80px;
    display: none;
}

.message {
    font-size: 28px;
    margin-top: 20px;
    display: none;
}
</style>
</head>

<body>

<div class="container">
    <h1>Click Here ❤️</h1>
    <button onclick="showLove()">Tap Me 💋</button>

    <div class="bouquet" id="bouquet">💐</div>
    <div class="message" id="message">
        Loveee Youu Soo Much Mishuu 🫂💋🌸✨
    </div>
</div>

<script>
function showLove() {
    document.getElementById("bouquet").style.display = "block";
    document.getElementById("message").style.display = "block";
}
</script>

</body>
</html>

```
