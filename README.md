# Bad-Debt Prediction

## Work flow
Sample data -> Cleaning (missing values, imbalance) -> Train and compare 5 algorithms
-> Save CatBoost + HistGradientBoosting -> FastAPI (app.py) -> HTML/CSS page
-> Docker (pack) -> Railway (run online) -> Live link

App flow: Customer ID -> Details -> Raw risk score -> Confidence interval -> Verdict

## 1. VS Code-ல் run செய்ய
1. Python 3.13 மற்றும் VS Code install செய்யுங்கள் (VS Code-ல் Python extension).
2. Zip-ஐ extract செய்து, File > Open Folder > bad-debt.
3. Terminal > New Terminal:

       python -m venv .venv
       .venv\Scripts\activate          (Mac/Linux: source .venv/bin/activate)
       pip install -r requirements-train.txt
       python train.py
       uvicorn app:app --reload

4. Browser-ல் http://127.0.0.1:8000
   (PowerShell activate error வந்தால்: Set-ExecutionPolicy -Scope Process Bypass)

## 2. Docker (Docker Desktop ஓடிக்கொண்டிருக்க வேண்டும்)
    docker build -t bad-debt .
    docker run -p 8000:8000 bad-debt

## 3. Railway (Node.js தேவை)
    npm i -g @railway/cli
    railway login
    railway init
    railway up
    railway domain        (public link கிடைக்கும்)

## Files
- train.py : data உருவாக்கம், cleaning, training, comparison
- app.py : API (customer lookup, prediction, report)
- static/index.html : HTML + CSS + JavaScript screen
- models/ : model.pkl, customers.csv, metrics.json
- Dockerfile : app build செய்யும் steps

## Mentor-க்கு விளக்கம்
1. Problem: பணம் கட்டாத customers-க்கு விற்றால் loss. விற்கும் முன்பே risk கண்டுபிடிப்பதே நோக்கம்.
2. Data: 1000 sample (synthetic) customers, 6 features. உண்மையான company data அல்ல.
3. Cleaning: income-ல் missing values. Boosting models அதை நேரடியாக கையாளும்;
   Logistic Regression / Random Forest-க்கு median நிரப்பினேன்.
4. Imbalance: bad debt சுமார் 28% தான், அதனால் class weights பயன்படுத்தினேன்.
5. Models: Logistic Regression, Random Forest, XGBoost, CatBoost, HistGradientBoosting.
   Sample data-வில் Logistic Regression-க்கு அதிக ROC-AUC. Data ஒரு எளிய linear formula-வில்
   உருவானதால் அது எதிர்பார்த்ததே. Session task படி app-ல் CatBoost + HistGradientBoosting சராசரி.
6. Raw risk score: ஒவ்வொரு model-ன் score, மற்றும் CatBoost-ன் raw log-odds.
   Class weights இருப்பதால் இது துல்லியமான probability அல்ல, risk score.
7. Confidence interval: training data-வை 25 முறை resample செய்து 25 model ஜோடிகள்;
   அவற்றின் 5% - 95% வரம்பு (90%). அகலமாக இருந்தால் model-க்கு உறுதி குறைவு.
8. Verdict: score 50% அல்லது மேல் என்றால் Bad debt. Interval 50%-ஐ கடந்தால் manual review.
9. Feature importance: credit_score முதலிடம் (models/metrics.json பாருங்கள்).
10. Report: எல்லா customers-ன் risk CSV (/report).
11. Docker = lunch box போல app-ஐ pack செய்வது. Railway = அதை online-ல் ஓட வைப்பது.
12. இன்னும் செய்யாதது: login / security. இது demo மட்டும்.

## Video (ஒரே take, cut இல்லை)
Live link திற -> ID type செய் -> Check customer -> Details -> Raw score -> Interval -> Verdict.
"# bad_debt_predictions" 
