<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Life Earn & Help</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#B48B60',
                        lightbeige: '#FDF8F2',
                        softbeige: '#F3E9DC',
                        darkbeige: '#8B6A47',
                        textmain: '#5C4228',
                        textlight: '#7A5C3E',
                    },
                    fontFamily: {
                        sans: ['Arial', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .btn-nav {
                @apply px-6 py-2.5 rounded-full bg-white border-2 border-primary text-textmain font-bold text-base hover:bg-primary hover:text-white transition-all duration-200 shadow-md;
            }
            .btn-nav.active {
                @apply bg-primary text-white border-primary;
            }
            .card {
                @apply bg-white rounded-2xl p-6 shadow-lg border border-softbeige;
            }
            .item-btn {
                @apply w-full text-left px-4 py-3 my-1.5 rounded-lg bg-lightbeige hover:bg-softbeige text-textmain font-medium transition;
            }
            .process-box {
                @apply bg-lightbeige border border-softbeige rounded-lg p-4 my-3 text-center;
            }
            .build-box {
                @apply bg-softbeige border border-primary rounded-lg p-4 my-3 text-center;
            }
            h2 {
                @apply text-2xl font-extrabold text-textmain mb-5;
            }
            h3 {
                @apply text-xl font-bold text-textmain mb-3;
            }
            p, label {
                @apply text-base text-textlight;
            }

            /* Animations */
            @keyframes blend {
                0% { transform: rotate(0deg); }
                25% { transform: rotate(20deg); }
                50% { transform: rotate(0deg); }
                75% { transform: rotate(-20deg); }
                100% { transform: rotate(0deg); }
            }
            @keyframes spinFast {
                0% { transform: rotate(0deg); }
                100% { transform: rotate(360deg); }
            }
            @keyframes printMove {
                0% { transform: translateX(0); }
                50% { transform: translateX(10px); }
                100% { transform: translateX(0); }
            }
            @keyframes paperOut {
                0% { transform: translateY(-10px); opacity: 0; }
                100% { transform: translateY(0); opacity: 1; }
            }
            @keyframes dogMove {
                0% { transform: translateY(0) rotate(0); }
                25% { transform: translateY(-3px) rotate(2deg); }
                50% { transform: translateY(0) rotate(0); }
                75% { transform: translateY(-3px) rotate(-2deg); }
                100% { transform: translateY(0) rotate(0); }
            }
            @keyframes eat {
                0% { transform: scale(1); }
                50% { transform: scale(1.05); }
                100% { transform: scale(1); }
            }

            .animate-blend { animation: blend 0.5s infinite ease-in-out; }
            .animate-spin-fast { animation: spinFast 0.2s linear infinite; }
            .animate-print { animation: printMove 0.8s infinite ease-in-out; }
            .animate-paper { animation: paperOut 2s ease-out forwards; }
            .animate-dog { animation: dogMove 1.2s infinite ease-in-out; }
            .animate-eat { animation: eat 0.6s infinite ease-in-out; }

            /* Custom Drawing Styles */
            .blender-body {
                width: 60px; height: 80px;
                background: #8B6A47;
                border-radius: 8px;
                position: relative;
                margin: 0 auto;
            }
            .blender-top {
                width: 70px; height: 30px;
                background: #B48B60;
                border-radius: 50% 50% 0 0;
                position: absolute;
                top: -15px; left: -5px;
            }
            .blender-blade {
                width: 30px; height: 2px;
                background: #333;
                position: absolute;
                top: 50%; left: 15px;
                transform-origin: center;
            }

            .printer-body {
                width: 90px; height: 60px;
                background: #5C4228;
                border-radius: 6px;
                position: relative;
                margin: 0 auto;
            }
            .printer-top {
                width: 70px; height: 15px;
                background: #7A5C3E;
                position: absolute;
                top: -10px; left: 10px;
                border-radius: 4px 4px 0 0;
            }
            .paper {
                width: 60px; height: 40px;
                background: #FDF8F2;
                border: 1px solid #B48B60;
                position: absolute;
                top: 40px; left: 15px;
                border-radius: 2px;
                display: none;
            }

            .dog {
                width: 50px; height: 40px;
                background: #B48B60;
                border-radius: 50% 50% 40% 40%;
                position: relative;
                display: inline-block;
                margin: 0 8px;
            }
            .dog-ear {
                width: 15px; height: 20px;
                background: #8B6A47;
                border-radius: 50%;
                position: absolute;
                top: -8px;
            }
            .ear-left { left: 5px; transform: rotate(-20deg); }
            .ear-right { right: 5px; transform: rotate(20deg); }
            .food-bowl {
                width: 30px; height: 15px;
                background: #7A5C3E;
                border-radius: 50%;
                margin: 0 auto;
                margin-top: 5px;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-r from-lightbeige to-softbeige min-h-screen font-sans">

    <header class="py-7 text-center">
        <h1 class="text-4xl md:text-5xl text-textmain font-black tracking-wider">Life Earn & Help</h1>
    </header>

    <nav class="max-w-6xl mx-auto px-4 mb-10 flex flex-wrap justify-center gap-4">
        <button class="btn-nav active" onclick="showSection('profile')">
            <i class="fa fa-user mr-2"></i> My Profile
        </button>
        <button class="btn-nav" onclick="showSection('earn')">
            <i class="fa fa-briefcase mr-2"></i> Earn Money
        </button>
        <button class="btn-nav" onclick="showSection('store')">
            <i class="fa fa-shopping-cart mr-2"></i> Store & Supplies
        </button>
        <button class="btn-nav" onclick="showSection('donate')">
            <i class="fa fa-heart mr-2"></i> Donate
        </button>
    </nav>

    <main class="max-w-4xl mx-auto px-4 pb-12">

        <!-- MY PROFILE -->
        <section id="profile" class="block">
            <div class="card text-center">
                <h2><i class="fa fa-user-circle mr-2"></i> My Account</h2>
                <p class="mb-5">Play, earn, buy what you need, and help others.</p>
                <input type="text" id="userName" placeholder="Enter your name" class="w-full max-w-sm mx-auto block px-4 py-3 border-2 border-softbeige rounded-lg focus:outline-none focus:border-primary text-textmain font-medium mb-5">
                <button onclick="createAccount()" class="bg-primary hover:bg-darkbeige text-white px-7 py-2.5 rounded-lg font-bold shadow-md transition">
                    <i class="fa fa-star mr-2"></i> Create Account
                </button>
                <div id="userStatus" class="mt-6 hidden">
                    <p class="text-xl">Welcome, <span id="displayName" class="font-extrabold text-textmain"></span></p>
                    <p class="mt-3 text-xl">Wallet: <span class="font-bold text-textmain">₱<span id="wallet">500</span></span></p>
                </div>
            </div>
        </section>

        <!-- EARN MONEY -->
        <section id="earn" class="hidden">
            <div class="card">
                <h2><i class="fa fa-briefcase mr-2"></i> Earn Money & Work</h2>

                <!-- FARM SYSTEM -->
                <div class="mb-7 p-5 bg-lightbeige rounded-xl border border-primary">
                    <h3>My Farm</h3>
                    <div class="grid grid-cols-3 gap-3 mb-4 text-center text-lg font-medium text-textmain">
                        <p>Seeds: <span id="seedCount" class="font-bold">10</span></p>
                        <p>Growing: <span id="growingCount" class="font-bold">0</span></p>
                        <p>Ready: <span id="harvestedCount" class="font-bold">0</span></p>
                    </div>
                    <div class="flex flex-wrap gap-3 mb-4 justify-center">
                        <button onclick="buySeeds()" class="bg-softbeige text-textmain px-4 py-2 rounded-lg hover:bg-primary hover:text-white font-semibold transition">Buy Seeds (₱10 each)</button>
                        <button onclick="plantCrops()" class="bg-softbeige text-textmain px-4 py-2 rounded-lg hover:bg-primary hover:text-white font-semibold transition">Plant Crops</button>
                        <button onclick="harvestCrops()" class="bg-softbeige text-textmain px-4 py-2 rounded-lg hover:bg-primary hover:text-white font-semibold transition">Harvest</button>
                        <button onclick="sellCrops()" class="bg-softbeige text-textmain px-4 py-2 rounded-lg hover:bg-primary hover:text-white font-semibold transition">Sell Crops (₱15 each)</button>
                    </div>
                    <div id="farmProcess" class="hidden">
                        <p class="text-textlight mb-2">Seeds are growing. Please wait 10 seconds.</p>
                        <div class="w-full h-3 bg-gray-200 rounded-full overflow-hidden">
                            <div id="farmProgress" class="h-full w-0 rounded-full bg-primary transition-all duration-[10000ms] ease-linear"></div>
                        </div>
                    </div>
                    <p id="farmMessage" class="text-textlight mt-2 font-medium"></p>
                </div>

                <!-- JOBS -->
                <div class="grid md:grid-cols-2 gap-5">
                    <!-- COFFEE SHOP WITH WORKING BLENDER -->
                    <div class="p-5 bg-lightbeige rounded-xl border border-primary">
                        <h3>Coffee Shop</h3>
                        <p class="mb-4 font-medium">Tools needed: Blender, Coffee Brewer, Mugs</p>
                        
                        <div class="h-32 bg-softbeige rounded-lg mb-4 flex items-center justify-center relative overflow-hidden">
                            <div id="coffeeIdle" class="text-center">
                                <div class="blender-body">
                                    <div class="blender-top"></div>
                                    <div class="blender-blade"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Ready to work</p>
                            </div>
                            <div id="coffeeWorking" class="hidden text-center">
                                <div class="blender-body animate-blend">
                                    <div class="blender-top"></div>
                                    <div class="blender-blade animate-spin-fast"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Blending drinks...</p>
                            </div>
                        </div>

                        <div id="buildBlenderBox" class="build-box">
                            <p class="mb-3 font-semibold text-textmain">No Blender yet. Build one first.</p>
                            <button onclick="buildBlender()" class="w-full bg-primary hover:bg-darkbeige text-white py-2.5 rounded-lg font-bold transition">Build Blender (₱150)</button>
                        </div>

                        <button id="workCoffeeBtn" onclick="workCoffee()" class="w-full bg-softbeige hover:bg-primary hover:text-white text-textmain font-bold py-2.5 rounded-lg hidden transition">Start Shift (Earn ₱80)</button>
                        
                        <div id="coffeeProcess" class="process-box hidden mt-4">
                            <p class="font-medium">Preparing orders...</p>
                            <div class="w-full h-2.5 bg-gray-200 rounded-full mt-3 overflow-hidden">
                                <div id="coffeeBar" class="h-full w-0 bg-primary rounded-full transition-all duration-200"></div>
                            </div>
                        </div>
                    </div>

                    <!-- PRINTING SHOP WITH WORKING PRINTER -->
                    <div class="p-5 bg-lightbeige rounded-xl border border-primary">
                        <h3>Printing Service</h3>
                        <p class="mb-4 font-medium">Tools needed: Printer, Paper, Ink</p>
                        
                        <div class="h-32 bg-softbeige rounded-lg mb-4 flex items-center justify-center relative overflow-hidden">
                            <div id="printIdle" class="text-center">
                                <div class="printer-body">
                                    <div class="printer-top"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Ready to print</p>
                            </div>
                            <div id="printWorking" class="hidden text-center">
                                <div class="printer-body animate-print">
                                    <div class="printer-top"></div>
                                    <div id="printPaper" class="paper animate-paper"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Printing documents...</p>
                            </div>
                        </div>

                        <div id="buildPrinterBox" class="build-box">
                            <p class="mb-3 font-semibold text-textmain">No Printer yet. Build one first.</p>
                            <button onclick="buildPrinter()" class="w-full bg-primary hover:bg-darkbeige text-white py-2.5 rounded-lg font-bold transition">Build Printer (₱250)</button>
                        </div>

                        <button id="workPrintBtn" onclick="workPrint()" class="w-full bg-softbeige hover:bg-primary hover:text-white text-textmain font-bold py-2.5 rounded-lg hidden transition">Start Work (Earn ₱50)</button>
                        
                        <div id="printProcess" class="process-box hidden mt-4">
                            <p class="font-medium">Processing files...</p>
                            <div class="w-full h-2.5 bg-gray-200 rounded-full mt-3 overflow-hidden">
                                <div id="printBar" class="h-full w-0 bg-primary rounded-full transition-all duration-200"></div>
                            </div>
                        </div>
                    </div>

                    <!-- DOG SHELTER WITH MOVING DOGS -->
                    <div class="p-5 bg-lightbeige rounded-xl border border-primary md:col-span-2">
                        <h3>Dog Shelter & Care</h3>
                        <p class="mb-4 font-medium">Take care of dogs, feed them, and earn income.</p>
                        
                        <div class="h-36 bg-softbeige rounded-lg mb-4 flex items-center justify-center gap-6 flex-wrap p-3">
                            <div id="shelterIdle" class="text-center">
                                <div class="dog animate-dog">
                                    <div class="dog-ear ear-left"></div>
                                    <div class="dog-ear ear-right"></div>
                                </div>
                                <div class="dog animate-dog" style="animation-delay: 0.3s;">
                                    <div class="dog-ear ear-left"></div>
                                    <div class="dog-ear ear-right"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Dogs resting</p>
                            </div>
                            <div id="shelterWorking" class="hidden text-center">
                                <div class="dog animate-eat">
                                    <div class="dog-ear ear-left"></div>
                                    <div class="dog-ear ear-right"></div>
                                    <div class="food-bowl"></div>
                                </div>
                                <div class="dog animate-eat" style="animation-delay: 0.2s;">
                                    <div class="dog-ear ear-left"></div>
                                    <div class="dog-ear ear-right"></div>
                                    <div class="food-bowl"></div>
                                </div>
                                <p class="text-sm text-textlight mt-2">Feeding & cleaning...</p>
                            </div>
                        </div>

                        <div id="buildShelterBox" class="build-box">
                            <p class="mb-3 font-semibold text-textmain">Shelter not ready. Build it first.</p>
                            <button onclick="buildShelter()" class="w-full bg-primary hover:bg-darkbeige text-white py-2.5 rounded-lg font-bold transition">Build Shelter (₱300)</button>
                        </div>

                        <button id="workShelterBtn" onclick="workShelter()" class="w-full bg-softbeige hover:bg-primary hover:text-white text-textmain font-bold py-2.5 rounded-lg hidden transition">Start Care Shift (Earn ₱120)</button>
                        
                        <div id="shelterProcess" class="process-box hidden mt-4">
                            <p class="font-medium">Looking after the dogs...</p>
                            <div class="w-full h-2.5 bg-gray-200 rounded-full mt-3 overflow-hidden">
                                <div id="shelterBar" class="h-full w-0 bg-primary rounded-full transition-all duration-200"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- STORE & SUPPLIES -->
        <section id="store" class="hidden">
            <div class="card">
                <h2><i class="fa fa-shopping-bag mr-2"></i> Store & Supplies</h2>

                <div class="mb-6">
                    <h3>Food & Meals</h3>
                    <button onclick="buyItem(40)" class="item-btn">Full Meal - ₱40</button>
                    <button onclick="buyItem(15)" class="item-btn">Snack - ₱15</button>
                    <button onclick="buyItem(10)" class="item-btn">Drink - ₱10</button>
                </div>

                <div class="mb-6">
                    <h3>Grocery</h3>
                    <button onclick="buyItem(20)" class="item-btn">Rice - ₱20</button>
                    <button onclick="buyItem(15)" class="item-btn">Eggs - ₱15</button>
                    <button onclick="buyItem(10)" class="item-btn">Bread - ₱10</button>
                    <button onclick="buyItem(18)" class="item-btn">Milk - ₱18</button>
                </div>

                <div class="mb-6">
                    <h3>School Supplies</h3>
                    <button onclick="buyItem(12)" class="item-btn">Notebook - ₱12</button>
                    <button onclick="buyItem(5)" class="item-btn">Pen - ₱5</button>
                    <button onclick="buyItem(8)" class="item-btn">Paper - ₱8</button>
                    <button onclick="buyItem(90)" class="item-btn">School Bag - ₱90</button>
                </div>

                <div class="mb-6">
                    <h3>Items & Merchandise</h3>
                    <button onclick="buyItem(25)" class="item-btn">Card Set - ₱25</button>
                    <button onclick="buyItem(30)" class="item-btn">Keychain - ₱30</button>
                    <button onclick="buyItem(18)" class="item-btn">Sticker Pack - ₱18</button>
                    <button onclick="buyItem(95)" class="item-btn">Mini Light - ₱95</button>
                    <button onclick="buyItem(40)" class="item-btn">Poster - ₱40</button>
                </div>

                <div>
                    <h3>Pharmacy</h3>
                    <button onclick="buyItem(25)" class="item-btn">Human Medicine - ₱25</button>
                    <button onclick="buyItem(35)" class="item-btn">Animal Medicine - ₱35</button>
                </div>
            </div>
        </section>

        <!-- DONATE -->
        <section id="donate" class="hidden">
            <div class="card">
                <h2><i class="fa fa-heart mr-2"></i> Donate</h2>
                <p class="mb-5 font-medium">Your donation will be recorded under your name.</p>

                <div class="bg-lightbeige p-5 rounded-xl border border-dashed border-primary mb-5">
                    <h4 class="font-bold text-textmain mb-3">For Homeless People</h4>
                    <input type="number" id="donateHomeless" min="1" class="w-full px-4 py-3 border border-softbeige rounded-lg mb-3 text-textmain font-medium" placeholder="Enter amount">
                    <button onclick="giveDonation('homeless')" class="w-full bg-primary hover:bg-darkbeige text-white py-2.5 rounded-lg font-bold transition">Donate Now</button>
                    <p id="noteHomeless" class="mt-3 text-textlight font-medium hidden">Donated by: <span id="nameHomeless"></span></p>
                </div>

                <div class="bg-lightbeige p-5 rounded-xl border border-dashed border-primary">
                    <h4 class="font-bold text-textmain mb-3">For Stray Animals</h4>
                    <input type="number" id="donateAnimals" min="1" class="w-full px-4 py-3 border border-softbeige rounded-lg mb-3 text-textmain font-medium" placeholder="Enter amount">
                    <button onclick="giveDonation('animals')" class="w-full bg-primary hover:bg-darkbeige text-white py-2.5 rounded-lg font-bold transition">Donate Now</button>
                    <p id="noteAnimals" class="mt-3 text-textlight font-medium hidden">Donated by: <span id="nameAnimals"></span></p>
                </div>
            </div>
        </section>

    </main>

    <footer class="text-center text-textlight text-sm pb-6 mt-4">
        &copy; 2026 Life Earn & Help. All Rights Reserved.
    </footer>

    <script>
        let userName = "";
        let wallet = 500;
        let seeds = 10;
        let growing = 0;
        let harvested = 0;
        let hasBlender = false;
        let hasPrinter = false;
        let hasShelter = false;

        function showSection(id) {
            document.querySelectorAll('section').forEach(sec => sec.classList.add('hidden'));
            document.getElementById(id).classList.remove('hidden');
            document.querySelectorAll('.btn-nav').forEach(btn => btn.classList.remove('active'));
            event.target.closest('button').classList.add('active');
        }

        function createAccount() {
            const nameInput = document.getElementById("userName").value.trim();
            if (!nameInput) return alert("Please enter your name first.");
            userName = nameInput;
            document.getElementById("displayName").textContent = userName;
            document.getElementById("userName").disabled = true;
            document.querySelector("#profile button").disabled = true;
            document.getElementById("userStatus").classList.remove("hidden");
            updateUI();
        }

        function updateUI() {
            document.getElementById("wallet").textContent = wallet;
            document.getElementById("seedCount").textContent = seeds;
            document.getElementById("growingCount").textContent = growing;
            document.getElementById("harvestedCount").textContent = harvested;
        }

        // FARM
        function buySeeds() {
            if (!userName) return alert("Create your account first.");
            let amount = Number(prompt("How many seeds do you want to buy? (₱10 each)"));
            if (isNaN(amount) || amount <= 0) return alert("Enter a valid number.");
            let cost = amount * 10;
            if (wallet >= cost) {
                wallet -= cost;
                seeds += amount;
                document.getElementById("farmMessage").textContent = "Bought " + amount + " seeds.";
                updateUI();
            } else {
                alert("Not enough money.");
            }
        }

        function plantCrops() {
            if (!userName) return alert("Create your account first.");
            if (seeds <= 0) return alert("No seeds left. Buy some first.");
            let amount = Number(prompt("How many seeds to plant? (Max: " + seeds + ")"));
            if (isNaN(amount) || amount <= 0 || amount > seeds) return alert("Invalid amount.");
            
            seeds -= amount;
            growing += amount;
            document.getElementById("farmMessage").textContent = "";
            document.getElementById("farmProcess").classList.remove("hidden");
            document.getElementById("farmProgress").style.width = "0%";
            updateUI();

            setTimeout(() => {
                document.getElementById("farmProgress").style.width = "100%";
            }, 100);

            setTimeout(() => {
                harvested += amount * 2;
                growing -= amount;
                document.getElementById("farmProcess").classList.add("hidden");
                document.getElementById("farmMessage").textContent = (amount * 2) + " crops are ready.";
                updateUI();
            }, 10000);
        }

        function harvestCrops() {
            if (!userName) return alert("Create your account first.");
            if (harvested <= 0) return alert("No crops ready yet.");
            alert("Harvested " + harvested + " crops.");
            updateUI();
        }

        function sellCrops() {
            if (!userName) return alert("Create your account first.");
            if (harvested <= 0) return alert("No crops to sell.");
            let earn = harvested * 15;
            wallet += earn;
            alert("Sold for ₱" + earn + ".");
            harvested = 0;
            updateUI();
        }

        // BUILD
        function buildBlender() {
            if (!userName) return alert("Create your account first.");
            if (wallet >= 150) {
                wallet -= 150;
                hasBlender = true;
                document.getElementById("buildBlenderBox").classList.add("hidden");
                document.getElementById("workCoffeeBtn").classList.remove("hidden");
                alert("Blender built successfully.");
                updateUI();
            } else {
                alert("Not enough money. Need ₱150.");
            }
        }

        function buildPrinter() {
            if (!userName) return alert("Create your account first.");
            if (wallet >= 250) {
                wallet -= 250;
                hasPrinter = true;
                document.getElementById("buildPrinterBox").classList.add("hidden");
                document.getElementById("workPrintBtn").classList.remove("hidden");
                alert("Printer built successfully.");
                updateUI();
            } else {
                alert("Not enough money. Need ₱250.");
            }
        }

        function buildShelter() {
            if (!userName) return alert("Create your account first.");
            if (wallet >= 300) {
                wallet -= 300;
                hasShelter = true;
                document.getElementById("buildShelterBox").classList.add("hidden");
                document.getElementById("workShelterBtn").classList.remove("hidden");
                alert("Dog Shelter built successfully.");
                updateUI();
            } else {
                alert("Not enough money. Need ₱300.");
            }
        }

        // WORK FUNCTIONS WITH ANIMATION
        function workCoffee() {
            if (!userName) return alert("Create your account first.");
            if (!hasBlender) return alert("Build Blender first.");
            document.getElementById("coffeeIdle").classList.add("hidden");
            document.getElementById("coffeeWorking").classList.remove("hidden");
            document.getElementById("coffeeProcess").classList.remove("hidden");
            document.getElementById("coffeeBar").style.width = "0%";
            let progress = 0;
            let interval = setInterval(() => {
                progress += 10;
                document.getElementById("coffeeBar").style.width = progress + "%";
                if (progress >= 100) {
                    clearInterval(interval);
                    wallet += 80;
                    alert("Earned ₱80.");
                    document.getElementById("coffeeProcess").classList.add("hidden");
                    document.getElementById("coffeeWorking").classList.add("hidden");
                    document.getElementById("coffeeIdle").classList.remove("hidden");
                    updateUI();
                }
            }, 200);
        }

        function workPrint() {
            if (!userName) return alert("Create your account first.");
            if (!hasPrinter) return alert("Build Printer first.");
            document.getElementById("printIdle").classList.add("hidden");
            document.getElementById("printWorking").classList.remove("hidden");
            document.getElementById("printPaper").style.display = "block";
            document.getElementById("printProcess").classList.remove("hidden");
            document.getElementById("printBar").style.width = "0%";
            let progress = 0;
            let interval = setInterval(() => {
                progress += 10;
                document.getElementById("printBar").style.width = progress + "%";
                if (progress >= 100) {
                    clearInterval(interval);
                    wallet += 50;
                    alert("Earned ₱50.");
                    document.getElementById("printProcess").classList.add("hidden");
                    document.getElementById("printWorking").classList.add("hidden");
                    document.getElementById("printIdle").classList.remove("hidden");
                    document.getElementById("printPaper").style.display = "none";
                    updateUI();
                }
            }, 200);
        }

        function workShelter() {
            if (!userName) return alert("Create your account first.");
            if (!hasShelter) return alert("Build Shelter first.");
            document.getElementById("shelterIdle").classList.add("hidden");
            document.getElementById("shelterWorking").classList.remove("hidden");
            document.getElementById("shelterProcess").classList.remove("hidden");
            document.getElementById("shelterBar").style.width = "0%";
            let progress = 0;
            let interval = setInterval(() => {
                progress += 10;
                document.getElementById("shelterBar").style.width = progress + "%";
                if (progress >= 100) {
                    clearInterval(interval);
                    wallet += 120;
                    alert("Earned ₱120.");
                    document.getElementById("shelterProcess").classList.add("hidden");
                    document.getElementById("shelterWorking").classList.add("hidden");
                    document.getElementById("shelterIdle").classList.remove("hidden");
                    updateUI();
                }
            }, 200);
        }

        // BUY & DONATE
        function buyItem(price) {
            if (!userName) return alert("Create your account first.");
            if (wallet >= price) {
                wallet -= price;
                alert("Paid ₱" + price + ".");
                updateUI();
            } else {
                alert("Not enough money.");
            }
        }

        function giveDonation(type) {
            if (!userName) return alert("Create your account first.");
            const input = document.getElementById("donate" + (type === "homeless" ? "Homeless" : "Animals"));
            const amount = Number(input.value);
            if (!amount || amount <= 0 || amount > wallet) return alert("Invalid amount or not enough money.");
            wallet -= amount;
            document.getElementById("name" + (type === "homeless" ? "Homeless" : "Animals")).textContent = userName;
            document.getElementById("note" + (type === "homeless" ? "Homeless" : "Animals")).classList.remove("hidden");
            alert("Donated ₱" + amount + ".");
            updateUI();
            input.value = "";
        }
    </script>

</body>
</html>
