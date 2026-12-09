# autosheet
set -e
R=/home/claude/CaseWriter; P=$R/app/src/main/java/com/casewriter
mkdir -p $P
cat > $R/settings.gradle.kts <<'EOF'
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositories { google(); mavenCentral() } }
rootProject.name = "CaseWriter"
include(":app")
EOF
cat > $R/build.gradle.kts <<'EOF'
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
EOF
echo "android.useAndroidX=true" > $R/gradle.properties
cat > $R/app/build.gradle.kts <<'EOF'
plugins { id("com.android.application"); id("org.jetbrains.kotlin.android") }
android {
    namespace = "com.casewriter"
    compileSdk = 34
    defaultConfig { applicationId = "com.casewriter"; minSdk = 26; targetSdk = 34; versionCode = 1; versionName = "1.0" }
    compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
    kotlinOptions { jvmTarget = "17" }
}
dependencies { implementation("androidx.core:core-ktx:1.13.1") }
EOF
cat > $R/app/src/main/AndroidManifest.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:label="Case Writer" android:icon="@android:drawable/ic_menu_edit"
        android:theme="@android:style/Theme.Material.Light">
        <activity android:name=".MainActivity" android:exported="true" android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
EOF
cat > $P/CaseData.kt <<'EOF'
package com.casewriter

sealed class F(val label: String)
class D(label: String, val opts: List<String>) : F(label)
class M(label: String, val opts: List<String>) : F(label)
class T(label: String, val hint: String, val num: Boolean) : F(label)
class Sec(val title: String, val fields: List<F>)

fun d(l: String, o: String): F = D(l, o.split("|"))
fun m(l: String, o: String): F = M(l, o.split("|"))
fun t(l: String, h: String = "", n: Boolean = false): F = T(l, h, n)

val SECTIONS: List<Sec> = listOf(
    Sec("1. Patient details", listOf(
        d("Department / case type", "General Medicine|General Surgery|Obstetrics & Gynaecology|Paediatrics|Orthopaedics|ENT|Ophthalmology|Psychiatry|Dermatology|Other"),
        t("Patient initials only (no full name)"),
        t("Age (years)", "", true),
        d("Sex", "Male|Female|Other"),
        d("Occupation", "Farmer|Agricultural labourer|Daily wage worker|Housewife|Student|Office / desk job|Business|Driver|Healthcare worker|Retired|Unemployed|Child (not working)|Other"),
        d("Residence", "Urban|Semi-urban|Rural"),
        d("Mode of admission", "Casualty / Emergency|OPD|Referred from another hospital|Transferred from another ward"),
        d("Informant and reliability", "Patient - reliable|Patient - unreliable|Attender - reliable|Attender - unreliable"),
        t("Date of admission", "dd-mm-yyyy")
    )),
    Sec("2. Chief complaints", listOf(
        m("Main complaint(s)", "Fever|Cough|Breathlessness|Chest pain|Palpitations|Abdominal pain|Vomiting|Diarrhoea|Constipation|Headache|Giddiness|Jaundice|Swelling of legs|Swelling of face|Weight loss|Loss of appetite|Easy fatiguability|Seizures|Altered sensorium|Weakness of limbs|Burning micturition|Reduced urine output|Bleeding|Joint pain|Skin rash|Back pain|Blood in stool|Haematemesis|Haemoptysis|Syncope|Other"),
        t("Duration (number)", "e.g. 3", true),
        d("Duration unit", "Hours|Days|Weeks|Months|Years")
    )),
    Sec("3. History of presenting illness", listOf(
        d("Onset", "Sudden|Acute (hours to days)|Gradual|Insidious"),
        d("Course", "Progressive|Static|Intermittent|Relapsing-remitting|Improving"),
        d("Severity", "Mild|Moderate|Severe|Life-threatening"),
        d("Fever pattern", "No fever|Continuous|Intermittent|Remittent|Relapsing|Low grade evening rise|With chills and rigors|High grade"),
        m("Aggravating factors", "Exertion|Rest|Lying down|Cough / deep breathing|Food intake|Fasting|Cold exposure|Posture / movement|Stress|Night time|Specific drug / allergen|Nil"),
        m("Relieving factors", "Rest|Medication|Sitting up|Leaning forward|Food / antacids|Vomiting|Defaecation|Warm application|Change of position|Nil"),
        m("Associated symptoms", "Fever|Chills|Night sweats|Weight loss|Nausea|Vomiting|Cough|Breathlessness|Chest pain|Palpitations|Sweating|Headache|Giddiness|Abdominal pain|Diarrhoea|Jaundice|Dark urine|Pale stools|Itching|Swelling|Bleeding|Rash|Joint pain|Weakness|Altered sensorium|Seizures|Nil"),
        m("Pertinent negatives", "No fever|No cough|No chest pain|No breathlessness|No vomiting|No bleeding|No weight loss|No loss of consciousness|No seizures|No jaundice|No urinary complaints|No bowel complaints"),
        d("Treatment before admission", "None|Self medication|Local practitioner|Government hospital|Private hospital|Traditional / herbal")
    )),
    Sec("4. Review of systems", listOf(
        m("Cardiovascular", "Chest pain|Palpitations|Dyspnoea on exertion|Orthopnoea|PND|Pedal oedema|Syncope|Claudication|Nil"),
        m("Respiratory", "Dry cough|Productive cough|Haemoptysis|Wheeze|Dyspnoea|Pleuritic chest pain|Night sweats|Hoarseness|Nil"),
        m("Gastrointestinal", "Dysphagia|Odynophagia|Heartburn|Nausea|Vomiting|Haematemesis|Abdominal pain|Distension|Diarrhoea|Constipation|Melaena|Jaundice|Nil"),
        m("Genitourinary", "Burning micturition|Frequency|Urgency|Haematuria|Oliguria|Polyuria|Nocturia|Incontinence|Flank pain|Frothy urine|Nil"),
        m("Nervous system", "Headache|Seizures|Syncope|Vertigo|Limb weakness|Numbness / tingling|Speech disturbance|Visual disturbance|Memory loss|Altered sensorium|Tremors|Nil"),
        m("Musculoskeletal and skin", "Joint pain|Joint swelling|Morning stiffness|Back pain|Muscle pain|Rash|Itching|Photosensitivity|Oral ulcers|Nil"),
        m("Endocrine and haematology", "Polyphagia|Polydipsia|Heat intolerance|Cold intolerance|Weight gain|Weight loss|Easy bruising|Bleeding gums|Fatigue|Nil")
    )),
    Sec("5. Past history", listOf(
        m("Past medical illness", "Diabetes mellitus|Hypertension|Tuberculosis|Bronchial asthma|COPD|CAD / MI|Stroke|Epilepsy|Thyroid disorder|CKD|Liver disease / jaundice|HIV|Rheumatic fever|Malignancy|Anaemia|Psychiatric illness|None"),
        m("Past surgery / procedures", "Appendicectomy|Cholecystectomy|Hernia repair|Caesarean section|Hysterectomy|Cardiac surgery|Orthopaedic surgery|Blood transfusion|Previous hospitalisation|None"),
        m("Current medications", "Antihypertensives|Insulin|Oral hypoglycaemics|Antiplatelets / anticoagulants|Statins|Bronchodilators / inhalers|Oral steroids|NSAIDs|Antitubercular drugs|Antiepileptics|Thyroxine|Diuretics|Antibiotics|Herbal / traditional|None"),
        d("Drug allergy", "No known allergy|Penicillin|Sulfa drugs|NSAIDs|Other"),
        d("Immunisation status", "Complete|Incomplete|Unknown")
    )),
    Sec("6. Personal, family and social history", listOf(
        d("Diet", "Vegetarian|Mixed|Non-vegetarian|Eggetarian"),
        d("Appetite", "Normal|Reduced|Increased|Loss of appetite"),
        d("Sleep", "Normal|Disturbed|Insomnia|Hypersomnia"),
        d("Bowel habits", "Regular|Constipation|Diarrhoea|Alternating|Melaena / blood in stool"),
        d("Bladder habits", "Normal|Frequency|Oliguria|Retention|Incontinence|Dysuria"),
        d("Smoking", "Never|Current smoker|Ex-smoker"),
        d("Alcohol", "Never|Occasional|Regular|Chronic / heavy|Ex-drinker"),
        d("Tobacco / pan chewing", "No|Yes"),
        d("Substance abuse", "None|Cannabis|Opioids|Other"),
        d("Menstrual history (females)", "Not applicable|Regular cycles|Irregular cycles|Menorrhagia|Amenorrhoea|Postmenopausal"),
        t("LMP / Obstetric formula (G P L A)"),
        m("Family history", "Diabetes|Hypertension|CAD|Stroke|Tuberculosis|Asthma|Cancer|Epilepsy|Thyroid disease|Similar illness in family|Consanguinity|None"),
        d("Socioeconomic status (Kuppuswamy)", "Upper (I)|Upper-middle (II)|Lower-middle (III)|Upper-lower (IV)|Lower (V)"),
        d("Housing", "Pucca house|Semi-pucca|Kutcha|Overcrowded|Slum"),
        d("Drinking water source", "Piped / tap|Bore well|Open well|Tanker|Bottled / RO"),
        d("Sanitation", "Own toilet|Shared toilet|Open defaecation"),
        d("Contact history", "No contact|TB contact|Other infectious contact")
    )),
    Sec("7. General examination", listOf(
        d("General condition", "Good|Fair|Poor|Critical"),
        d("Built", "Thin|Average|Well built|Obese"),
        d("Nourishment", "Well nourished|Moderately nourished|Malnourished"),
        d("Consciousness / orientation", "Alert and oriented|Drowsy|Confused|Stuporous|Comatose"),
        d("Pallor", "Absent|Mild|Moderate|Severe"),
        d("Icterus", "Absent|Present"),
        d("Cyanosis", "Absent|Peripheral|Central"),
        d("Clubbing", "Absent|Grade 1|Grade 2|Grade 3|Grade 4"),
        d("Koilonychia", "Absent|Present"),
        d("Lymphadenopathy", "Absent|Cervical|Axillary|Inguinal|Generalised"),
        d("Pedal oedema", "Absent|Pitting - mild|Pitting - moderate|Pitting - severe|Non-pitting"),
        d("Other oedema", "None|Facial puffiness|Sacral|Anasarca"),
        d("Dehydration", "None|Mild|Moderate|Severe"),
        d("JVP", "Not raised|Raised"),
        d("Thyroid", "Not enlarged|Diffusely enlarged|Nodular")
    )),
    Sec("8. Vitals", listOf(
        t("Temperature (F)", "e.g. 101", true),
        t("Pulse (per min)", "", true),
        d("Pulse character", "Regular - normal volume|Regular - low volume|Irregularly irregular|Regularly irregular|Bounding|Thready"),
        t("Blood pressure (mmHg)", "e.g. 120/80"),
        t("Respiratory rate (per min)", "", true),
        t("SpO2 (%)", "", true),
        t("Weight (kg)", "", true),
        t("Height (cm)", "", true),
        t("Random blood sugar (mg/dl)", "", true),
        d("Pain score (0-10)", "0|1|2|3|4|5|6|7|8|9|10")
    )),
    Sec("9. Cardiovascular system", listOf(
        d("Inspection", "Normal|Precordial bulge|Visible pulsation|Scar"),
        d("Apex beat", "Normal (5th ICS MCL)|Shifted laterally|Shifted down and out|Heaving|Tapping|Not palpable"),
        d("Thrill / heave", "None|Thrill|Parasternal heave|Palpable P2"),
        d("Heart sounds", "S1 S2 normal|Loud S1|Soft S1|Loud P2|Split S2|S3 gallop|S4|Muffled"),
        d("Murmur", "None|Ejection systolic|Pansystolic|Early diastolic|Mid-diastolic|Continuous|Pericardial rub"),
        d("Murmur location", "Not applicable|Apex|Left sternal edge|Aortic area|Pulmonary area|Radiating to axilla|Radiating to carotids")
    )),
    Sec("10. Respiratory system", listOf(
        d("Chest shape", "Normal|Barrel|Pectus excavatum|Pectus carinatum|Kyphoscoliosis|Asymmetrical"),
        d("Trachea", "Central|Deviated to right|Deviated to left"),
        d("Chest movements", "Equal bilaterally|Reduced on right|Reduced on left|Reduced bilaterally"),
        d("Percussion note", "Resonant|Dull|Stony dull|Hyper-resonant|Tympanic"),
        d("Breath sounds", "Vesicular|Diminished vesicular|Bronchial|Absent|Harsh"),
        m("Added sounds", "None|Wheeze|Fine crepitations|Coarse crepitations|Rhonchi|Pleural rub|Stridor"),
        d("Vocal resonance", "Normal|Increased|Decreased|Absent"),
        m("Area involved", "Right upper zone|Right mid zone|Right lower zone|Left upper zone|Left mid zone|Left lower zone|Bilateral basal|Generalised")
    )),
    Sec("11. Abdomen", listOf(
        d("Shape", "Flat|Scaphoid|Distended|Obese|Everted umbilicus"),
        m("Tenderness / guarding", "None|Epigastric|Right hypochondrium|Left hypochondrium|Right iliac fossa|Left iliac fossa|Suprapubic|Umbilical|Generalised|Rebound tenderness|Guarding / rigidity"),
        m("Organomegaly / mass", "None|Hepatomegaly|Splenomegaly|Renal mass|Abdominal mass|Palpable bladder"),
        d("Ascites", "Absent|Mild|Moderate|Tense (shifting dullness present)"),
        d("Hernial orifices", "Normal|Hernia present"),
        d("Bowel sounds", "Normal|Sluggish|Absent|Hyperactive / tinkling"),
        d("Per rectal examination", "Not done|Normal|Abnormal")
    )),
    Sec("12. Nervous system", listOf(
        d("Higher mental functions", "Normal|Impaired memory|Disoriented|Aphasia|Confused"),
        d("GCS - Eye", "4 Spontaneous|3 To voice|2 To pain|1 None"),
        d("GCS - Verbal", "5 Oriented|4 Confused|3 Words only|2 Sounds only|1 None"),
        d("GCS - Motor", "6 Obeys|5 Localises|4 Withdraws|3 Flexion|2 Extension|1 None"),
        d("Cranial nerves", "Intact|Optic nerve abnormal|Ocular motor palsy|Facial palsy - UMN|Facial palsy - LMN|Bulbar palsy|Multiple abnormal"),
        d("Neck stiffness / Kernig sign", "Absent|Present"),
        d("Tone", "Normal|Hypotonia|Spasticity|Lead-pipe rigidity|Cogwheel rigidity"),
        d("Power (MRC grade)", "5/5 all limbs|4/5|3/5|2/5|1/5|0/5"),
        d("Distribution of weakness", "None|Right hemiparesis|Left hemiparesis|Paraparesis|Quadriparesis|Monoparesis"),
        d("Deep tendon reflexes", "Normal|Brisk|Diminished|Absent"),
        d("Plantar response", "Flexor bilaterally|Extensor on right|Extensor on left|Extensor bilaterally"),
        d("Sensory system", "Normal|Reduced|Glove and stocking loss|Sensory level present"),
        d("Cerebellar signs", "Absent|Present"),
        d("Gait", "Normal|Hemiplegic|Ataxic|Spastic|Parkinsonian|Waddling|Unable to walk")
    )),
    Sec("13. Skin and locomotor", listOf(
        m("Findings", "Normal|Joint swelling|Joint tenderness|Deformity|Rash|Purpura|Ulcer|Nodules|Scars")
    )),
    Sec("14. Investigations", listOf(
        m("Haematology done", "Hb|TLC / DLC|Platelet count|ESR|Peripheral smear|PCV|Reticulocyte count|PT / INR|Blood grouping"),
        m("Biochemistry done", "Blood sugar|HbA1c|Urea and creatinine|Electrolytes|LFT|Lipid profile|Amylase / lipase|Calcium|Uric acid|TFT|Troponin / CK-MB|ABG|Serum albumin"),
        m("Microbiology / serology done", "Blood culture|Urine culture|Sputum AFB / CBNAAT|Malaria test|Dengue NS1 / IgM|Widal / Typhidot|HIV / HBsAg / HCV|Scrub typhus IgM|Leptospira IgM|Stool routine / culture|CSF analysis"),
        m("Urine tests done", "Routine|Albumin|Sugar|Microscopy|24 hour protein"),
        m("Imaging and ECG done", "ECG|Chest X-ray|Other X-ray|USG abdomen|2D Echo|CT head|CT chest|CT abdomen|MRI brain|Doppler|Endoscopy|Spirometry"),
        m("Key abnormal results", "Anaemia|Leucocytosis|Leucopenia|Thrombocytopenia|Raised ESR|Raised CRP|Raised creatinine|Raised urea|Hyponatraemia|Hyperkalaemia|Hypokalaemia|Raised bilirubin|Raised SGOT / SGPT|Raised ALP|Hypoalbuminaemia|Hyperglycaemia|Raised HbA1c|Raised troponin|Abnormal TFT|Proteinuria|Pyuria|Glycosuria|Ketonuria"),
        d("ECG finding", "Not done|Normal|Sinus tachycardia|Atrial fibrillation|ST elevation|ST depression / T inversion|LVH|Bundle branch block|Heart block|Other"),
        d("Chest X-ray finding", "Not done|Normal|Consolidation|Pleural effusion|Cardiomegaly|Pneumothorax|Cavity|Hilar lymphadenopathy|Pulmonary oedema|Hyperinflation"),
        d("USG abdomen finding", "Not done|Normal|Hepatomegaly|Fatty liver|Splenomegaly|Ascites|Gallstones|Renal calculi|Hydronephrosis|CKD changes|Mass lesion"),
        t("Other important values / results")
    )),
    Sec("15. Diagnosis and management", listOf(
        d("System involved", "Cardiovascular|Respiratory|Gastrointestinal|Hepatobiliary|Renal|Neurological|Endocrine|Haematological|Infectious disease|Rheumatological|Obstetric / Gynaecological|Paediatric|Surgical|Psychiatric|Other"),
        t("My provisional diagnosis"),
        t("My differential diagnoses"),
        m("Treatment given", "IV fluids|Antibiotics|Antipyretics|Oxygen|Diuretics|Insulin|Anticoagulants|Antihypertensives|Bronchodilators|Steroids|Antiepileptics|Blood transfusion|Surgery planned|Other"),
        t("Plan / comments")
    ))
)
EOF
python3 - <<'EOF'
import re
s=open('/home/claude/CaseWriter/app/src/main/java/com/casewriter/CaseData.kt').read()
bad=[o for _,o in re.findall(r'\b([dm])\("[^"]*",\s*"([^"]*)"\)',s) if ',' in o]
print("options with comma:",bad)
print("fields:",len(re.findall(r'\b[dmt]\("',s)))
EOF
