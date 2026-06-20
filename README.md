<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global Visa Inquiry Portal</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans">

    <!-- Navigation Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-2">
                <span class="text-2xl font-bold text-blue-600">Visa</span>
                <span class="text-2xl font-light text-slate-500">Query</span>
            </div>
            <nav class="hidden md:flex gap-6 text-sm font-medium text-slate-600">
                <a href="#check-eligibility" class="hover:text-blue-600 transition">Check Eligibility</a>
                <a href="#track" class="hover:text-blue-600 transition">Track Application</a>
                <a href="#requirements" class="hover:text-blue-600 transition">Requirements</a>
            </nav>
            <button class="bg-blue-600 text-white text-sm font-medium px-4 py-2 rounded-lg hover:bg-blue-700 transition">
                Start Application
            </button>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="bg-gradient-to-r from-blue-900 to-indigo-950 text-white py-20 px-4">
        <div class="max-w-4xl mx-auto text-center">
            <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight mb-4">
                Simplify Your Visa Process
            </h1>
            <p class="text-lg text-blue-100 mb-8 max-w-2xl mx-auto">
                Check up-to-date requirements, track live application status, and resolve inquiries instantly.
            </p>
            
            <!-- Quick Search Widget -->
            <div class="bg-white p-4 rounded-xl shadow-xl max-w-3xl mx-auto text-slate-800 grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-400 mb-1 text-left">Where from?</label>
                    <select class="w-full bg-slate-50 border border-slate-200 rounded-lg p-2.5 text-sm focus:outline-none focus:border-blue-500">
                        <option>Select Origin Country</option>
                        <option>India</option>
                        <option>United States</option>
                        <option>United Kingdom</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-400 mb-1 text-left">Going to?</label>
                    <select class="w-full bg-slate-50 border border-slate-200 rounded-lg p-2.5 text-sm focus:outline-none focus:border-blue-500">
                        <option>Select Destination</option>
                        <option>Germany</option>
                        <option>Canada</option>
                        <option>Japan</option>
                    </select>
                </div>
                <div class="flex items-end">
                    <button class="w-full bg-blue-600 text-white font-medium py-2.5 rounded-lg hover:bg-blue-700 transition shadow-md">
                        Check Requirements
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Core Features Section -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        
        <!-- Track Application Section -->
        <section id="track" class="mb-20 max-w-xl mx-auto bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="text-center mb-6">
                <h2 class="text-2xl font-bold tracking-tight">Track Your Status</h2>
                <p class="text-sm text-slate-500 mt-1">Enter your details to check the progress of your application.</p>
            </div>
            <form class="space-y-4" onsubmit="event.preventDefault();">
                <div>
                    <label class="block text-sm font-medium text-slate-700 mb-1">Application Reference Number</label>
                    <input type="text" placeholder="e.g., VFS-12345678" class="w-full border border-slate-200 rounded-lg p-3 text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none">
                </div>
                <div>
                    <label class="block text-sm font-medium text-slate-700 mb-1">Passport Number</label>
                    <input type="text" placeholder="e.g., A1234567" class="w-full border border-slate-200 rounded-lg p-3 text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none">
                </div>
                <button class="w-full bg-slate-900 text-white font-medium py-3 rounded-lg hover:bg-slate-800 transition">
                    Track Real-Time Status
                </button>
            </form>
        </section>

        <!-- Process Guide -->
        <section id="requirements" class="border-t border-slate-200 pt-16">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-slate-900">How the Process Works</h2>
                <p class="text-slate-500 mt-2">Get through your inquiry and submission in four simple stages.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="relative">
                    <div class="bg-blue-50 text-blue-600 font-bold rounded-xl w-12 h-12 flex items-center justify-center mb-4 text-lg">1</div>
                    <h3 class="font-semibold text-lg mb-1">Check Eligibility</h3>
                    <p class="text-slate-500 text-sm">Verify specific documentation requirements based on your passport profile.</p>
                </div>
                <div class="relative">
                    <div class="bg-blue-50 text-blue-600 font-bold rounded-xl w-12 h-12 flex items-center justify-center mb-4 text-lg">2</div>
                    <h3 class="font-semibold text-lg mb-1">Fill Application</h3>
                    <p class="text-slate-500 text-sm">Complete official visa application structures cleanly online.</p>
                </div>
                <div class="relative">
                    <div class="bg-blue-50 text-blue-600 font-bold rounded-xl w-12 h-12 flex items-center justify-center mb-4 text-lg">3</div>
                    <h3 class="font-semibold text-lg mb-1">Book Appointment</h3>
                    <p class="text-slate-500 text-sm">Schedule biometrics and document verification at a local center.</p>
                </div>
                <div class="relative">
                    <div class="bg-blue-50 text-blue-600 font-bold rounded-xl w-12 h-12 flex items-center justify-center mb-4 text-lg">4</div>
                    <h3 class="font-semibold text-lg mb-1">Track Passport</h3>
                    <p class="text-slate-500 text-sm">Monitor passport return delivery statuses instantly right here.</p>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-8 border-t border-slate-800 text-center text-sm">
        <p>&copy; 2026 Visa Query Portal. Designed for streamlined global immigration tracking.</p>
    </footer>

</body>
</html>
