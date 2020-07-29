## Methods

The method of characterising patients is given [in this guide](https://github.com/reality/komenti_guide/blob/master/patients.md). However, this experiment was performed using an earlier prototype of the Komenti software. Documents analysed came from the University Hospitals Birmingham NHS trust, and were previously identified as concerning patients with hypertrophic cardiomyopathy, collected on XXX. Manual validation was performed by a clinical expert in cardiology.

## Results

### Overall Counts

Patients: 822

Patients with AF: 115

Patients with AF and no positive mention of anti-coagulation drug: 39

### Manual validation

Patients: 52
 
#### Per-class accuracy:

* ramipril::status::yes: 95.2380952381% (21 samples with 20 correct)
* apixaban::status::yes: 100% (4 samples with 4 correct)
* warfarin::family_status::no: 100% (1 samples with 1 correct)
* spironolactone::status::yes: 85.7142857143% (7 samples with 6 correct)
* warfarin::status::yes: 100% (17 samples with 17 correct)
* spironolactone::status::maybe: 100% (1 samples with 1 correct)
* lisinopril::status::yes: 100% (1 samples with 1 correct)
* losartan::status::yes: 100% (7 samples with 7 correct)
* losartan::status::maybe: 0% (1 samples with 0 correct)
* warfarin::status::maybe: 0% (1 samples with 0 correct)
* candesartan::status::yes: 87.5% (8 samples with 7 correct)
* ramipril::status::maybe: 100% (1 samples with 1 correct)
* rivaroxaban::status::yes: 100% (4 samples with 4 correct)
* dabigatran::status::yes: 100% (1 samples with 1 correct)
* eplerenone::status::yes: 100% (1 samples with 1 correct)
* ivabradine::status::yes: 100% (1 samples with 1 correct)
* edoxaban::status::yes: 100% (1 samples with 1 correct)
 
### Overall performance 

* yes accuracy: 95.8904109589% (73 samples)
* no accuracy: 90.9090909091% (11 samples)
* maybe accuracy: 50% (4 samples)
 
* overall accuracy: 93.5897435897% (78 samples)
 
* precision: 0.9589041096
* recall: 0.9859154930
* f-measure: 0.97222222224839891976