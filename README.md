
<html lang="en">
<head>
<meta charset="UTF-8">
<title>7 Days of Love ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
    body {
        margin: 0;
        font-family: 'Comic Sans MS', cursive;
        background: linear-gradient(135deg, #ffd6e8, #ffeef5);
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }

    .card {
        background: #fff;
        width: 330px;
        padding: 22px;
        border-radius: 22px;
        text-align: center;
        box-shadow: 0 15px 30px rgba(255,77,109,0.25);
        animation: fade 0.5s ease;
    }

    h2 {
        color: #ff4d6d;
        margin-bottom: 10px;
    }

    p {
        color: #555;
        font-size: 17px;
    }

    img {
        width: 180px;
        margin: 12px 0;
        border-radius: 16px;
    }

    button {
        padding: 10px 20px;
        border: none;
        border-radius: 25px;
        margin: 8px;
        font-size: 16px;
        cursor: pointer;
    }

    .yes {
        background: #ff4d6d;
        color: #fff;
    }

    .no {
        background: #ccc;
    }

    @keyframes fade {
        from { opacity: 0; transform: scale(0.95); }
        to { opacity: 1; transform: scale(1); }
    }
</style>
</head>
<body>

<div class="card" id="app"></div>

<script>
let step = 0;

const pages = [
    {
        title: "Ready for 7 days of love?",
        img: "https://i.pinimg.com/564x/1b/6a/25/1b6a25f4c3b7d5f02e50a8d7c4bb8b13.jpg",
        buttons: `
            <button class="yes" onclick="next()">YES</button>
            <button class="no" onclick="nope()">NO</button>
        `
    },
    {
        title: "Happy Rose Day 🌹",
        img: "https://i.pinimg.com/564x/3b/07/30/3b07305eafc4f2b0bbcc8c8b9d5f2a43.jpg",
        text: "A rose for my cutest girl 🌹💕"
    },
    {
        title: "Happy Propose Day 💍",
        img: "https://i.pinimg.com/564x/5a/4b/9c/5a4b9c2b92b29c3e5a7ff0c9d89b2c70.jpg",
        text: "Will you be mine forever? 🥺❤️"
    },
    {
        title: "Happy Chocolate Day 🍫",
        img: "https://i.pinimg.com/564x/aa/2e/4c/aa2e4caa0b6c1ed1f7bbbd7d14b28d59.jpg",
        text: "Life is sweeter with you 😋"
    },
    {
        title: "Happy Teddy Day 🧸",
        img: "https://i.pinimg.com/564x/92/0f/33/920f33720c17a9b8d2d42fdfd5c5c8aa.jpg",
        text: "This teddy misses you 🤍"
    },
    {
        title: "Happy Promise Day 🤞",
        img: "https://i.pinimg.com/564x/1a/33/55/1a3355d01f96c03b2d9f0ffdf52d94c2.jpg",
        text: "I promise to always choose you 💖"
    },
    {
        title: "Happy Hug Day 🤗",
        img: "https://i.pinimg.com/564x/f8/9b/41/f89b418cb8f3c7a95e64c22c4f5bba92.jpg",
        text: "Sending you a warm hug 🤗"
    },
    {
        title: "Happy Kiss Day 😘",
        img: "https://i.pinimg.com/564x/7b/59/4d/7b594dca96ffbbf2f7bbd5b0a5c6a0f1.jpg",
        text: "Saving all my kisses for you 😘"
    },
    {
        title: "Happy Valentine’s Day ❤️",
        img: "https://i.pinimg.com/564x/4d/ab/9b/4dab9b8f8d64f0cbbf71c07c7c41a9c9.jpg",
        text: "I love you more every day 💕"
    }
];

function render() {
    const page = pages[step];
    document.getElementById("app").innerHTML = `
        <h2>${page.title}</h2>
        <img src="${page.img}" alt="cute bear">
        <p>${page.text || ""}</p>
        ${page.buttons || `<button class="yes" onclick="next()">Next</button>`}
    `;
}

function next() {
    step++;
    if (step >= pages.length) step = pages.length - 1;
    render();
}

function nope() {
    document.getElementById("app").innerHTML = `
        <h2>Why did you click NO? 🥺</h2>
        <img src="https://i.pinimg.com/564x/6e/28/7f/6e287f8db9a64c4e57c6a5f1e5c7b5e7.jpg">
        <button class="yes" onclick="render()">Try Again</button>
    `;
}

render();
</script>

</body>
</html>
