Cypress has been designed to be an entirely free and open software project, using a stack of free and open source software dependency modules.  Foremost in this stack, Cypress uses the open source MongoDB document-based database for data persistence.  When deployed, the Cypress software tool relies on a number of other modules to provide its full functionality. 

The Cypress project uses Bundler to manage its dependencies.  Calculation of CQMs is handled by a general purpose Quality Measure Engine.  The Quality Measure Engine supports the 44 Stage 1 Meaningful Use Clinical Quality Measures defined for Stage 1 Meaningful Use.  This software supports the addition of new measures to address the ongoing evolution of quality measurement requirements.

**Testing Data Flow**

The Cypress database is initially populated with the Cypress Test Records and the Cypress Quality Measure Engine is used to compute the results of the Stage 1 Meaningful Use Clinical Quality Measures.  Clinicians have validated these results.   The detailed clinical content of the Cypress Test Records, and inclusion of each patient within the population, numerator, denominator and exclusion groups for each measure can be viewed within the Cypress GUI.  The records can be exported from Cypress via either ASTM CCR XML or HITSP C32 XML format.

The vendor imports the Cypress Test Records into their EHR system or module, and uses their system’s native Stage 1 Meaningful Use Clinical Quality Measure engine to produce Stage 1 Meaningful Use Clinical Quality Measure calculation results.  These results are exported by the vendor in PQRI format, and imported into Cypress where they can be compared to the result computed by the Cypress Quality Measure Engine.  Individual patient records can be viewed to try to resolve discrepancies.

**Operational Data Flow**

If used in an operational process, Cypress provides a testing community member with a dashboard listing all of the vendors undergoing operational testing along with their scores.  

A testing community member’s Test Proctor could generate a randomized Test Deck based on the initial patient Test Deck. The randomized records introduce variability to the patient data.  When operating in this mode, the Cypress Quality Measure Engine is needed to compute quality results for the records in the validation dataset.  

Under the supervision of the Test Proctor, the vendor would import the patient records expressed in either the HITSP C32 XML format or the ASTM CCR XML format into their EHR system or module.  These patients are used in their system’s native Stage 1 Meaningful Use Clinical Quality Measure engine to produce Stage 1 Meaningful Use Clinical Quality Measure calculation results.  These results would then be exported by the vendor in PQRI XML format, and presented by a test proctor for import into Cypress where they could be compared to the result computed by the Cypress Quality Measure Engine.  Again, if there are issues with the results calculated by an EHR vendor, the individual patient records may be viewed inside of Cypress to try to resolve discrepancies.

**Web Interface**

Cypress is a modern HTML5-based web application that leverages the jQuery JavaScript library with additional plug-ins.  The user interface has been tested on Firefox version 3.5 and higher, Microsoft Internet Explorer 8, Apple Safari 4, and Google Chrome 8 and higher.  The application provides a number of web pages that render the contents of the Cypress database and these are shown below.

The Testing Dashboard allows a testing community proctor to review all software that is undergoing operational testing, their associated score (Pass or Fail), the measures covered, as well as vendor and testing body points of contact.  The test proctor could drill down into a particular product to see the Vendor Results page that details the measures covered by the certification, along with a comparison to the quality results produced by the Cypress Quality Measure Engine and a Pass/Fail state by measure.  Results of a particular measure could be inspected by going to the Cypress Clinical Quality Measure View.  This view identifies the status of each patient in the input data set relative to the population, denominator, numerator, and exclusion categories for a given Stage 1 Meaningful Use Clinical Quality Measure.  If a particular patient is of interest, a user could drill down to look at the clinical data and associated Stage 1 Meaningful Use Clinical Quality Measure categorization results for an individual patient.
 
