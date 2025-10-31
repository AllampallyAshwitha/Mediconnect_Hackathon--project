🏥 MediConnect — Smart Health Assistant
📘 Overview

MediConnect is a smart web-based health assistant that helps users identify possible illnesses based on their symptoms.
It provides multilingual support (English, Telugu, Hindi) and gives personalized suggestions like Typhoid, Viral Fever, Migraine, or Common Cold, and recommends whether to consult a doctor or take rest.

🌐 Features

🌍 Multi-language support — English, Telugu, Hindi

🤒 Symptom-based diagnosis — Detects possible illness based on symptoms

🧠 Interactive flow — Step-by-step questions and additional symptom selection

🏥 Nearby hospital suggestion if the condition is severe

🔙 Back navigation works on every page

💾 Uses localStorage to store user language and symptoms temporarily

🧩 Pages in the Project
File	Purpose
index.html	Starting page of the app
language.html	Lets user choose preferred language
details.html	Collects basic information (like name, age)
symptoms.html	Displays main symptoms (fever, headache, cold, others)
additionalSymptoms.html	Fever-related symptoms
additionalSymptoms1.html	Headache-related symptoms
additionalSymptoms2.html	Cold-related symptoms
additionalQuestions.html	Asks about duration, severity, and medicines
result.html	Displays final diagnosis and advice
hospitals.html	Shows nearby hospitals if user needs a doctor
others.html	For other unspecified symptoms
style.css	Common stylesheet for design and layout
🧠 How It Works

The user selects a language.

Enters basic details and selects symptoms.

Based on the chosen symptom:

Fever → goes to additionalSymptoms.html

Headache → goes to additionalSymptoms1.html

Cold → goes to additionalSymptoms2.html

Others → goes to others.html

The system then asks additional questions.

Finally, a result is shown:

If symptoms match Typhoid or Viral Fever, suggests visiting a hospital.

If symptoms match Migraine or Common Cold, suggests home care or fluids.

If condition is severe, redirects to hospitals.html with nearby hospital info.
⚙️ Technologies Used

HTML5 — for structure

CSS3 — for design and alignment

JavaScript — for language switching, page navigation, and logic

LocalStorage — to store language and symptom data
