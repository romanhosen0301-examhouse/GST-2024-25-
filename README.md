<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>কুইজ প্রতিযোগিতা - GST 2024-25</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 25px;
            text-align: center;
        }

        .creator-name {
            font-size: 1.1em;
            font-weight: 600;
            letter-spacing: 2px;
            margin-bottom: 8px;
            opacity: 0.95;
        }

        .header h1 {
            font-size: 1.8em;
            margin-bottom: 8px;
        }

        .timer {
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 25px;
            border-radius: 50px;
            display: inline-block;
            margin-top: 10px;
            font-size: 1.1em;
            font-weight: bold;
        }

        .timer.warning {
            background: rgba(255, 68, 68, 0.3);
            animation: pulse 1s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .quiz-content {
            padding: 20px;
        }

        .question-card {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 18px;
            margin-bottom: 15px;
            border-left: 4px solid #667eea;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
        }

        .question-card:hover {
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            transform: translateY(-2px);
        }

        .question-number {
            display: inline-block;
            background: #667eea;
            color: white;
            padding: 4px 12px;
            border-radius: 15px;
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 0.85em;
        }

        .question-text {
            font-size: 1em;
            margin-bottom: 15px;
            color: #2d3748;
            font-weight: 500;
            line-height: 1.5;
        }

        .options {
            display: grid;
            gap: 10px;
        }

        .option {
            background: white;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            padding: 12px 15px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
        }

        .option:hover {
            border-color: #667eea;
            background: #f7fafc;
            transform: translateX(3px);
        }

        .option input[type="radio"] {
            margin-right: 12px;
            width: 18px;
            height: 18px;
            cursor: pointer;
        }

        .option label {
            cursor: pointer;
            flex: 1;
            font-size: 0.95em;
            line-height: 1.4;
        }

        .option input[type="radio"]:checked ~ label,
        .option:has(input[type="radio"]:checked) label {
            font-weight: bold;
            color: #667eea;
        }

        .option:has(input[type="radio"]:checked) {
            background: #eef2ff;
            border-color: #667eea;
        }

        .question-card.answered .option:not(:has(input[type="radio"]:checked)) {
            opacity: 0.6;
            pointer-events: none;
        }

        .submit-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 14px 40px;
            font-size: 1.1em;
            border-radius: 50px;
            cursor: pointer;
            display: block;
            margin: 25px auto;
            font-weight: bold;
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 28px rgba(102, 126, 234, 0.5);
        }

        .submit-btn:active {
            transform: translateY(-1px);
        }

        .result {
            display: none;
            text-align: center;
            padding: 40px;
        }

        .result.show {
            display: block;
        }

        .score {
            font-size: 4em;
            font-weight: bold;
            color: #667eea;
            margin: 20px 0;
        }

        .result-message {
            font-size: 1.5em;
            margin: 20px 0;
            color: #2d3748;
        }

        .restart-btn {
            background: #48bb78;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2em;
            border-radius: 50px;
            cursor: pointer;
            margin-top: 20px;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .restart-btn:hover {
            background: #38a169;
            transform: translateY(-2px);
        }

        .progress-bar {
            background: #e2e8f0;
            height: 8px;
            border-radius: 10px;
            margin: 20px 0;
            overflow: hidden;
        }

        .progress-fill {
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.5em;
            }
            
            .creator-name {
                font-size: 0.95em;
            }
            
            .timer {
                font-size: 1em;
                padding: 8px 18px;
            }
            
            .question-text {
                font-size: 0.95em;
            }

            .option label {
                font-size: 0.9em;
            }
            
            .quiz-content {
                padding: 15px;
            }

            .question-card {
                padding: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="creator-name">ROMAN HOSSAIN</div>
            <h1>🎯 কুইজ প্রতিযোগিতা - GST 2024-25</h1>
            <div class="timer" id="timer">⏰ সময়: ৩০:০০</div>
            <div class="progress-bar">
                <div class="progress-fill" id="progressBar"></div>
            </div>
        </div>

        <form id="quizForm" class="quiz-content">
            <!-- প্রশ্ন ১ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১</span>
                <div class="question-text">উইঘুর সম্প্রদায় কোন দেশের অধিবাসী?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q1a" name="q1" value="A">
                        <label for="q1a">A. ভুটান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1b" name="q1" value="B">
                        <label for="q1b">B. কম্বোডিয়া</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1c" name="q1" value="C">
                        <label for="q1c">C. নেপাল</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1d" name="q1" value="D">
                        <label for="q1d">D. চীন</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২</span>
                <div class="question-text">G-7 কোন ধরনের সংগঠন?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q2a" name="q2" value="A">
                        <label for="q2a">A. আঞ্চলিক</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2b" name="q2" value="B">
                        <label for="q2b">B. অর্থনৈতিক</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2c" name="q2" value="C">
                        <label for="q2c">C. সামরিক</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2d" name="q2" value="D">
                        <label for="q2d">D. রাজনৈতিক</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৩ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৩</span>
                <div class="question-text">বিডিআর হত্যাকাণ্ড কখন সংঘটিত হয়?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q3a" name="q3" value="A">
                        <label for="q3a">A. ২১ ফেব্রুয়ারি, ২০০৭</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3b" name="q3" value="B">
                        <label for="q3b">B. ২৩ ফেব্রুয়ারি, ২০০৮</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3c" name="q3" value="C">
                        <label for="q3c">C. ২৮ ফেব্রুয়ারি, ২০০৯</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3d" name="q3" value="D">
                        <label for="q3d">D. ২৫ ফেব্রুয়ারি, ২০০৯</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৪ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৪</span>
                <div class="question-text">'ম্যাগনাকার্টা' কোন ধরনের চুক্তি?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q4a" name="q4" value="A">
                        <label for="q4a">A. বাণিজ্য চুক্তি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4b" name="q4" value="B">
                        <label for="q4b">B. শান্তি চুক্তি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4c" name="q4" value="C">
                        <label for="q4c">C. সাংস্কৃতিক চুক্তি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4d" name="q4" value="D">
                        <label for="q4d">D. সীমান্ত চুক্তি</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৫ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৫</span>
                <div class="question-text">২০২৫ সালে অনুষ্ঠিত বিমসটেক সম্মেলনের প্রতিপাদ্য কী ছিল?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q5a" name="q5" value="A">
                        <label for="q5a">A. Sustainable Development, Prosperity and Cooperation</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5b" name="q5" value="B">
                        <label for="q5b">B. Prosperous, Resilient and Open BIMSTC</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5c" name="q5" value="C">
                        <label for="q5c">C. Regional Connectivity and Trade Expansion</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5d" name="q5" value="D">
                        <label for="q5d">D. Ensuring Peace and Security</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৬ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৬</span>
                <div class="question-text">কোন দুইজন বিজ্ঞানী ২০২৪ সালে মেশিন লার্নিং এবং আর্টিফিশিয়াল নিউরাল নেটওয়ার্ক এর ক্ষেত্রে অবদান এর জন্য নোবেল পুরস্কার অর্জন করেন?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q6a" name="q6" value="A">
                        <label for="q6a">A. John J. Hopfield, Geoffrey E. Hinton</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q6b" name="q6" value="B">
                        <label for="q6b">B. Alex Aiken, Peter Bailis</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q6c" name="q6" value="C">
                        <label for="q6c">C. Clark Barrett, Thomas Binford</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q6d" name="q6" value="D">
                        <label for="q6d">D. Adam Bonland, William Dall</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৭ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৭</span>
                <div class="question-text">SARS COV-2 এর পূর্ণরূপ কী?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q7a" name="q7" value="A">
                        <label for="q7a">A. Severe Acute Respiratory Syndrome Coronavirus 2</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q7b" name="q7" value="B">
                        <label for="q7b">B. Severe Acute Respiratory Symptom Coronavirus 2</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q7c" name="q7" value="C">
                        <label for="q7c">C. Severe Acurate Respiratory Syndrome Coronavirus 2</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q7d" name="q7" value="D">
                        <label for="q7d">D. Severe Acute Respiratory Syndrome Covid Virus 2</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৮ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৮</span>
                <div class="question-text">বাংলাদেশ জাতীয় নারী ফুটবল দল সম্প্রতি নিচের কোন পদক পেয়েছে?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q8a" name="q8" value="A">
                        <label for="q8a">A. স্বাধীনতা পুরস্কার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q8b" name="q8" value="B">
                        <label for="q8b">B. জাতীয় ক্রীড়া পুরস্কার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q8c" name="q8" value="C">
                        <label for="q8c">C. একুশে পদক</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q8d" name="q8" value="D">
                        <label for="q8d">D. বেগম রোকেয়া পদক</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৯ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৯</span>
                <div class="question-text">আল মাহমুদের 'সোনালী কাবিন' কোন ধরনের রচনা?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q9a" name="q9" value="A">
                        <label for="q9a">A. নৃত্যনাট্য</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q9b" name="q9" value="B">
                        <label for="q9b">B. কথাসাহিত্য</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q9c" name="q9" value="C">
                        <label for="q9c">C. কবিতা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q9d" name="q9" value="D">
                        <label for="q9d">D. উপন্যাস</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১০ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১০</span>
                <div class="question-text">বাংলাদেশের একমাত্র পারমাণবিক বিদ্যুৎকেন্দ্র কোথায় অবস্থিত?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q10a" name="q10" value="A">
                        <label for="q10a">A. ভেড়ামারা, কুষ্টিয়া</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q10b" name="q10" value="B">
                        <label for="q10b">B. রূপপুর, পাবনা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q10c" name="q10" value="C">
                        <label for="q10c">C. সিদ্ধিরগঞ্জ, নারায়ণগঞ্জ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q10d" name="q10" value="D">
                        <label for="q10d">D. কাপ্তাই, রাঙ্গামাটি</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১১ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১১</span>
                <div class="question-text">নিচের কোনটি Three Zeros তত্ত্বের অন্তর্ভুক্ত নয়?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q11a" name="q11" value="A">
                        <label for="q11a">A. Zero Hunger</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q11b" name="q11" value="B">
                        <label for="q11b">B. Zero Poverty</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q11c" name="q11" value="C">
                        <label for="q11c">C. Zero Unemployment</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q11d" name="q11" value="D">
                        <label for="q11d">D. Zero Net Carbon Emission</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১২ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১২</span>
                <div class="question-text">গাজায় ইসরাইলী বর্বরতা ও গণহত্যার বিরুদ্ধে কোন দেশ আন্তর্জাতিক আদালতে মামলা করেছে?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q12a" name="q12" value="A">
                        <label for="q12a">A. বাংলাদেশ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q12b" name="q12" value="B">
                        <label for="q12b">B. ইরান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q12c" name="q12" value="C">
                        <label for="q12c">C. সৌদি আরব</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q12d" name="q12" value="D">
                        <label for="q12d">D. দক্ষিণ আফ্রিকা</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৩ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৩</span>
                <div class="question-text">ISBN কোন বিষয়ের সাথে সম্পর্কিত?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q13a" name="q13" value="A">
                        <label for="q13a">A. বই প্রকাশনা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q13b" name="q13" value="B">
                        <label for="q13b">B. সংবাদপত্র প্রকাশনা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q13c" name="q13" value="C">
                        <label for="q13c">C. চলচ্চিত্র</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q13d" name="q13" value="D">
                        <label for="q13d">D. অনলাইন প্রকাশনা</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৪ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৪</span>
                <div class="question-text">জুলাই গণঅভ্যুত্থানে শহীদ আবু সাঈদকে নিয়ে অঙ্কিত শিল্পকর্মের নাম কী?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q14a" name="q14" value="A">
                        <label for="q14a">A. উন্নত মম শির</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q14b" name="q14" value="B">
                        <label for="q14b">B. অকুতোভয়</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q14c" name="q14" value="C">
                        <label for="q14c">C. বিদ্রোহী</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q14d" name="q14" value="D">
                        <label for="q14d">D. দুরন্ত</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৫ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৫</span>
                <div class="question-text">কোন নিয়মে জোয়ার-ভাটা নিরূপণ করা হয়?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q15a" name="q15" value="A">
                        <label for="q15a">A. কার্যকারণ নিয়মে</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q15b" name="q15" value="B">
                        <label for="q15b">B. অভেদ নিয়মে</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q15c" name="q15" value="C">
                        <label for="q15c">C. বিরোধ নিয়মে</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q15d" name="q15" value="D">
                        <label for="q15d">D. মধ্যাকর্ষণ নিয়মে</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৬ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৬</span>
                <div class="question-text">'September on Jessore Road' কবিতাটির রচয়িতা কে?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q16a" name="q16" value="A">
                        <label for="q16a">A. অ্যালেন গিন্সবার্গ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q16b" name="q16" value="B">
                        <label for="q16b">B. জর্জ হ্যারিসন</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q16c" name="q16" value="C">
                        <label for="q16c">C. শামসুর রাহমান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q16d" name="q16" value="D">
                        <label for="q16d">D. আল মাহমুদ</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৭ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৭</span>
                <div class="question-text">কোন মাটির পানি ধারণ ক্ষমতা সবচেয়ে বেশি?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q17a" name="q17" value="A">
                        <label for="q17a">A. বেলে মাটি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q17b" name="q17" value="B">
                        <label for="q17b">B. এঁটেল মাটি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q17c" name="q17" value="C">
                        <label for="q17c">C. দো-আঁশ মাটি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q17d" name="q17" value="D">
                        <label for="q17d">D. পলি মাটি</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৮ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৮</span>
                <div class="question-text">নিচের কোনটি ইলন মাস্ক এর সাথে সম্পর্কিত নয়?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q18a" name="q18" value="A">
                        <label for="q18a">A. হোয়্যাটস অ্যাপ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q18b" name="q18" value="B">
                        <label for="q18b">B. টুইটার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q18c" name="q18" value="C">
                        <label for="q18c">C. স্পেস এক্স</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q18d" name="q18" value="D">
                        <label for="q18d">D. টেসলা</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ১৯ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ১৯</span>
                <div class="question-text">ভাষা শহীদ আবুল বরকত ঢাকা বিশ্ববিদ্যালয়ের কোন বিভাগের ছাত্র ছিলেন?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q19a" name="q19" value="A">
                        <label for="q19a">A. প্রাণরসায়ন</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q19b" name="q19" value="B">
                        <label for="q19b">B. রাষ্ট্রবিজ্ঞান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q19c" name="q19" value="C">
                        <label for="q19c">C. সমাজবিজ্ঞান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q19d" name="q19" value="D">
                        <label for="q19d">D. বাংলা</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২০ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২০</span>
                <div class="question-text">বাংলাদেশের কোন জেলা ভারত ও মিয়ানমারের উভয় সীমান্তের সাথে যুক্ত?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q20a" name="q20" value="A">
                        <label for="q20a">A. বান্দরবান</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q20b" name="q20" value="B">
                        <label for="q20b">B. কক্সবাজার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q20c" name="q20" value="C">
                        <label for="q20c">C. খাগড়াছড়ি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q20d" name="q20" value="D">
                        <label for="q20d">D. রাঙ্গামাটি</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২১ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২১</span>
                <div class="question-text">সুন্দরবনের কত শতাংশ বাংলাদেশের অভ্যন্তরে অবস্থিত?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q21a" name="q21" value="A">
                        <label for="q21a">A. প্রায় ৩৪ শতাংশ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q21b" name="q21" value="B">
                        <label for="q21b">B. প্রায় ৫১ শতাংশ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q21c" name="q21" value="C">
                        <label for="q21c">C. প্রায় ৬২ শতাংশ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q21d" name="q21" value="D">
                        <label for="q21d">D. প্রায় ৭৫ শতাংশ</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২২ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২২</span>
                <div class="question-text">WTO কবে প্রতিষ্ঠিত হয়?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q22a" name="q22" value="A">
                        <label for="q22a">A. ১৯৮৫</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q22b" name="q22" value="B">
                        <label for="q22b">B. ১৯৯৫</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q22c" name="q22" value="C">
                        <label for="q22c">C. ১৯৯৮</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q22d" name="q22" value="D">
                        <label for="q22d">D. ২০০১</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৩ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৩</span>
                <div class="question-text">'Knowledge is power' উক্তিটি কার?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q23a" name="q23" value="A">
                        <label for="q23a">A. অ্যাডাম স্মিথ</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q23b" name="q23" value="B">
                        <label for="q23b">B. ম্যাক্সওয়েবার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q23c" name="q23" value="C">
                        <label for="q23c">C. বার্ট্রান্ড রাসেল</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q23d" name="q23" value="D">
                        <label for="q23d">D. পিটার অ্যাবেলার্ড</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৪ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৪</span>
                <div class="question-text">আর্টিফিশিয়াল ইন্টেলিজেন্স (AI) ধারণার জনক কে?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q24a" name="q24" value="A">
                        <label for="q24a">A. মারভিন মিনস্কি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q24b" name="q24" value="B">
                        <label for="q24b">B. গুলিয়েলমো মার্কনি</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q24c" name="q24" value="C">
                        <label for="q24c">C. বিল গেটস</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q24d" name="q24" value="D">
                        <label for="q24d">D. জন ম্যাকার্থি</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৫ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৫</span>
                <div class="question-text">জাতিসংঘ শান্তিরক্ষা বাহিনী কোন কাজটি করে?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q25a" name="q25" value="A">
                        <label for="q25a">A. যুদ্ধাক্রান্ত এলাকায় কোন পক্ষের সাথে যুদ্ধ করা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q25b" name="q25" value="B">
                        <label for="q25b">B. যুদ্ধবিধ্বস্ত এলাকায় প্রশাসনকে সহায়তা করা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q25c" name="q25" value="C">
                        <label for="q25c">C. রাজনৈতিক অস্থির কোন দেশের সরকারকে সহযোগিতা করা</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q25d" name="q25" value="D">
                        <label for="q25d">D. জাতিসংঘের ত্রাণ বিতরণ করা</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৬ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৬</span>
                <div class="question-text">ক্রিকেট পিচের দৈর্ঘ্য কত?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q26a" name="q26" value="A">
                        <label for="q26a">A. ৫৬ ফুট</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q26b" name="q26" value="B">
                        <label for="q26b">B. ৬৬ ফুট</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q26c" name="q26" value="C">
                        <label for="q26c">C. ৭৬ ফুট</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q26d" name="q26" value="D">
                        <label for="q26d">D. ৮৬ ফুট</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৭ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৭</span>
                <div class="question-text">জাতিসংঘের শরণার্থী বিষয়ক সংস্থার নাম কী?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q27a" name="q27" value="A">
                        <label for="q27a">A. UNCTAD</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q27b" name="q27" value="B">
                        <label for="q27b">B. UNHCR</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q27c" name="q27" value="C">
                        <label for="q27c">C. UNDP</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q27d" name="q27" value="D">
                        <label for="q27d">D. UNFCCC</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৮ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৮</span>
                <div class="question-text">'Ancient Society' গ্রন্থটি কার রচনা?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q28a" name="q28" value="A">
                        <label for="q28a">A. কার্ল মার্ক্স</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q28b" name="q28" value="B">
                        <label for="q28b">B. অগাস্ট কোঁতে</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q28c" name="q28" value="C">
                        <label for="q28c">C. ম্যাক্স ওয়েবার</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q28d" name="q28" value="D">
                        <label for="q28d">D. এল এইচ মর্গান</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ২৯ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ২৯</span>
                <div class="question-text">প্রেশার কুকারে রান্না তাড়াতাড়ি হয় কেন?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q29a" name="q29" value="A">
                        <label for="q29a">A. বন্ধ পাত্রে তাপ সংরক্ষিত হয়</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q29b" name="q29" value="B">
                        <label for="q29b">B. রান্নার জন্য শুধু তাপ নয়, চাপও কাজে লাগে</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q29c" name="q29" value="C">
                        <label for="q29c">C. উচ্চচাপে তরলের স্ফুটনাংক বৃদ্ধি পায়</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q29d" name="q29" value="D">
                        <label for="q29d">D. সঞ্চিত বাষ্প তাপ রান্নার সহায়ক</label>
                    </div>
                </div>
            </div>

            <!-- প্রশ্ন ৩০ -->
            <div class="question-card">
                <span class="question-number">প্রশ্ন ৩০</span>
                <div class="question-text">ক্রমানুসারে পরবর্তী সংখ্যাটি কী হবে? ২, ৬, ১২, ২০, ৩০, —?</div>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q30a" name="q30" value="A">
                        <label for="q30a">A. ৩৮</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q30b" name="q30" value="B">
                        <label for="q30b">B. ৪০</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q30c" name="q30" value="C">
                        <label for="q30c">C. ৪২</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q30d" name="q30" value="D">
                        <label for="q30d">D. ৪৪</label>
                    </div>
                </div>
            </div>

            <button type="submit" class="submit-btn">✅ উত্তর জমা দিন</button>
        </form>

        <div id="result" class="result">
            <h2>🎉 কুইজ সম্পন্ন!</h2>
            <div class="score" id="scoreDisplay"></div>
            <div class="result-message" id="resultMessage"></div>
            <button class="restart-btn" onclick="location.reload()">🔄 পুনরায় শুরু করুন</button>
        </div>
    </div>

    <script>
        // সঠিক উত্তরের তালিকা
        const answers = {
            q1: 'D', q2: 'B', q3: 'D', q4: 'B', q5: 'B',
            q6: 'A', q7: 'A', q8: 'C', q9: 'C', q10: 'B',
            q11: 'A', q12: 'D', q13: 'A', q14: 'A', q15: 'D',
            q16: 'A', q17: 'B', q18: 'A', q19: 'B', q20: 'D',
            q21: 'C', q22: 'B', q23: 'C', q24: 'D', q25: 'B',
            q26: 'B', q27: 'B', q28: 'D', q29: 'C', q30: 'C'
        };

        // টাইমার - ৩০ মিনিট = ১৮০০ সেকেন্ড
        let timeLeft = 1800;
        let timerInterval;

        function updateTimer() {
            const minutes = Math.floor(timeLeft / 60);
            const seconds = timeLeft % 60;
            const timerElement = document.getElementById('timer');
            timerElement.textContent = `⏰ সময়: ${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
            
            // শেষ ৫ মিনিটে সতর্কতা
            if (timeLeft <= 300) {
                timerElement.classList.add('warning');
            }
            
            if (timeLeft <= 0) {
                clearInterval(timerInterval);
                submitQuiz();
                alert('⏰ সময় শেষ! আপনার উত্তর স্বয়ংক্রিয়ভাবে জমা দেওয়া হয়েছে।');
            }
            
            timeLeft--;
        }

        // প্রগ্রেস বার আপডেট
        function updateProgress() {
            const totalQuestions = 30;
            let answeredQuestions = 0;
            
            for (let i = 1; i <= totalQuestions; i++) {
                if (document.querySelector(`input[name="q${i}"]:checked`)) {
                    answeredQuestions++;
                }
            }
            
            const progress = (answeredQuestions / totalQuestions) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
        }

        // সকল রেডিও বাটনে ইভেন্ট লিসেনার যোগ করুন
        document.querySelectorAll('input[type="radio"]').forEach(radio => {
            radio.addEventListener('change', function() {
                // প্রগ্রেস আপডেট
                updateProgress();
                
                // যে প্রশ্নে উত্তর দেওয়া হয়েছে সেটি লক করুন
                const questionCard = this.closest('.question-card');
                questionCard.classList.add('answered');
                
                // একবার সিলেক্ট করলে আর পরিবর্তন করা যাবে না
                const allRadios = questionCard.querySelectorAll('input[type="radio"]');
                allRadios.forEach(r => {
                    if (!r.checked) {
                        r.disabled = true;
                    }
                });
            });
        });

        // টাইমার শুরু
        timerInterval = setInterval(updateTimer, 1000);
        updateTimer();

        // ফর্ম সাবমিট
        document.getElementById('quizForm').addEventListener('submit', function(e) {
            e.preventDefault();
            submitQuiz();
        });

        function submitQuiz() {
            clearInterval(timerInterval);
            
            let score = 0;
            let correct = 0;
            let wrong = 0;
            let unanswered = 0;

            for (let question in answers) {
                const selected = document.querySelector(`input[name="${question}"]:checked`);
                if (selected) {
                    if (selected.value === answers[question]) {
                        score += 1;
                        correct++;
                    } else {
                        score -= 0.25; // ভুল উত্তরের জন্য 0.25 নম্বর কাটা
                        wrong++;
                    }
                } else {
                    unanswered++;
                }
            }

            const totalQuestions = Object.keys(answers).length;
            const percentage = ((score / totalQuestions) * 100).toFixed(1);

            document.getElementById('scoreDisplay').textContent = `${score.toFixed(2)}/${totalQuestions}`;
            
            let message = `সঠিক: ${correct} | ভুল: ${wrong} | উত্তরহীন: ${unanswered}<br><br>`;
            
            if (percentage >= 90) {
                message += '🏆 অসাধারণ! আপনি চমৎকার করেছেন!';
            } else if (percentage >= 75) {
                message += '🌟 খুব ভালো! চালিয়ে যান!';
            } else if (percentage >= 60) {
                message += '👍 ভালো প্রচেষ্টা! আরও অনুশীলন করুন।';
            } else if (percentage >= 40) {
                message += '💪 চেষ্টা চালিয়ে যান! আপনি পারবেন!';
            } else {
                message += '📚 আরও পড়াশোনা করুন এবং আবার চেষ্টা করুন।';
            }

            if (wrong > 0) {
                message += `<br><small style="color: #e53e3e;">* প্রতিটি ভুল উত্তরের জন্য ০.২৫ নম্বর কাটা হয়েছে</small>`;
            }

            document.getElementById('resultMessage').innerHTML = message;
            document.getElementById('quizForm').style.display = 'none';
            document.getElementById('result').classList.add('show');
        }
    </script>
</body>
</html>
