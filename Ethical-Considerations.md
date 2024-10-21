# Ethical Considerations

## Overview 
Most of our project’s features are designed for individuals taking medication, particularly those with ADHD. This focus raises various ethical issues that must be considered to make the application and hardware device more inclusive and accessible. To assess these concerns, our team developed a severity scale ranging from one to three (low to high). This scale evaluates the potential impact of ethical issues on users, the likelihood of legal problems if unaddressed, and the frequency of occurrence. After analysing and rating each ethical issue on all aspects of the scale, we can determine the consideration’s overall severity.

## Privacy of User Medicine and Schedule Data
### [Severity: Medium to High]
### User Group: General Users

**User Impact: 3/3** Given the sensitive nature of our project and subsequent data - such as users specific medications, routines, and appointments - there is a significant risk of breaching user privacy. This could lead to a loss of trust, discouraging users from engaging with our design. To mitigate this risk and facilitate security with users there is a requirement for robust data protection measures and transparency.

**Legal Concerns: ⅔** The privacy laws in Australia specifically - and globally in general - would ensure that the incorrect handling of medical information poses a legal concern if not properly addressed.

**Frequency: 3/3** An argument can be made that our rating is too high for frequency, but we operate on the assumption that there is a constant threat to data security - which necessitates continuous vigilance. 

Our design facilitates a need for the latest in security paradigms and technologies to ensure both responsible and correct handling of sensitive information. Further implementation would include strong encryption and authentication mechanisms. A design implication of this is not allowing the water bottle to contain any state on user data and purely act as an input/output driver” for clarity to ensure security is kept to the user’s device. We raise this issue for further design iterations and have incorporated elements into our current iteration. 

## # Informed Consent Risks

### [Severity: High]
### User Group: General Users, Research Participants

**User Impact: 3/3** Informed consent is a critical consideration both in conducting research and in the use of the app. For research participants, there is a risk that individuals may not fully understand the purpose of interviews or how their information will be used, leading to ethical concerns about autonomy. Similarly, within the app, users must clearly understand how their personal health data will be collected and who it will be shared with.

**Legal Concerns: 3/3** Both research ethics and healthcare app development are governed by strict legal frameworks, such as GDPR, HIPAA, and HREC guidelines. Failing to ensure proper informed consent in research could result in ethical violations and potential disqualification of study findings. Similarly, failure to secure user consent in compliance with legal standards could lead to severe penalties and fines.

**Frequency: 3/3** Lack of understanding of consent is a frequent issue in both research and app usage.

To address these concerns, our approach will involve designing a clear and straightforward consent process for both research participants and app users. For research, we will implement a consent protocol that ensures participants understand the scope of their involvement through plain language and verbal explanations where necessary. In the app, we will simplify the consent process using visual aids, concise summaries, and periodic prompts to remind users of their data-sharing settings, ensuring users are consistently informed and in control of their information.

## Accuracy of Medical Information

### [Severity: High]

### User Group: ADHD Users, Healthcare Providers

**User Impact: 3/3 ** Incorrect or outdated medication information could lead to dangerous health outcomes for users. Ensuring the app provides reliable, accurate reminders and information is crucial for user safety and health outcomes.(Tonsaker, Bartlett and Cvetan Trpkov, 2014)Lack of integration with healthcare professionals could result in users relying too heavily on the app without necessary professional oversight. 

**Legal Concerns: 3/3** Medical apps are subject to strict regulations regarding the accuracy of health information. Failure to provide accurate data could violate laws like the FDA’s guidelines on medical devices, potentially resulting in product recalls and legal consequences. While not a direct legal requirement, failing to integrate with healthcare professionals could raise concerns about medical negligence, particularly if users experience adverse health outcomes from using the app without professional guidance.

**Frequency: 2/3 **Although errors in medical information are not frequent, their potential severity warrants careful management and oversight.

To ensure medical accuracy, we will collaborate with licensed healthcare professionals throughout the app’s development. This partnership will help verify all medical content, including dosage reminders, and ensure the information provided is evidence-based and updated regularly. Additionally, the app will integrate a feedback mechanism allowing healthcare providers to review and recommend changes to the system. By bridging the gap between technology and professional care, we aim to enhance the app’s effectiveness while safeguarding user health.

## Risk of Combining Electronics with Water Bottle
### [Severity: Medium to High]
### User Group: Elderly and or users with further disabilities

**User Impact: 3/3**
Safety concerns arise for users with limited mobility or motor skills due to potential water-electronics interactions, necessitating proactive design measures.

**Legal Concerns: 3/3**
The design of a water bottle integrating sensors and motors requires careful attention to safety standards, such as AS/NZS 60509 (for protection against water ingress) and IEC 60335-1 (for the safety of electrical appliances). There is a responsibility that our design doesn’t bring harm to its users. 

**Frequency: ⅓**
With proper and rigorous quality control, the frequency of this consideration should be low across all users, but the potential severity for at-risk groups demands increased attention.


In response to the identified risks of combining electronics with the water bottle, we introduced what we feel is an innovative solution of having a moisture sensor that alerts users to potential leaks. This proactive solution not only addresses safety concerns but also represents a novel approach to alerting users to their device’s state. Further considerations will certainly be needed as the design progresses through additional iterations. We propose a clear separation between water and the electrical components at the base of the design, as well as ensuring good material choices, such as using non-conductive materials on the outside of the bottle for user safety. Lastly, ensuring power requirements of the design should further enhance safety and the impact of incidents.

## Gamification of Medicine Intake
### [Severity: Medium to High]
### User Group: Young Users and Competitive Individuals

**User Impact: 3/3**
Young users or highly competitive individuals may seek to engage more with the gamified aspects of the app, leading to a potential risk in mismanaging the use of medication (such as overuse, or not being truthful on schedules). This could present a significant health risk for users and as such we want to avoid gamification where possible.

**Legal Concerns: 2/3**
Our design could face legal challenges if gamification is proven to lead to harmful behaviours (overmedication in our case) This is especially concerning for younger users, who are more likely to interact with competitive elements.

**Frequency: 2/3**
As the gamification of most features are integral to user interaction, the likelihood of this issue arising if mishandled is moderate for this user group.

The use of competitive elements have been avoided to ensure that young or competitive users are not encouraged to take unnecessary risks. Our proposed design focuses on engagement without incentivizing potentially harmful behaviours. There is one aspect we are trialling which is the “streak” feature of interacting with friends - however, we highly suggest further consideration in future iterative cycles

## User Feedback and Reporting Mechanisms
### [Severity: Low to Medium]
### User Group: Frequent App Users

**User Impact: 1/3**
We identified that as this domain is highly personal, frequent users will want an outlet to voice their concerns or issues with the design. The absence of a feedback mechanism might lead to frustration, particularly for this group. The impact is low - but it's important to consider.

**Legal Concerns: 0/3**
This concern hasn’t identified any significant legal risk outside of “customer guarantees”, however as this design proposal is not’ considering marketability this is outside of scope.

**Frequency: 2/3**
Regular users will likely encounter any issues often due to frequent use and may find aspects of the design they want to improve or report.

Although this feature was not included in our proposed design due to time constraints, a feedback reporting mechanism is something we suggest for future design iterations.

## Conclusion

We have continuously evaluated ethical considerations across all stages of the design cycle - during research, stakeholder engagement, and user testing - ensuring that the diverse needs and vulnerabilities of various user groups are addressed. In considering our primary audience of individuals with ADHD, we acknowledged that their unique needs necessitate tailored designed solutions. Research in psychology indicates that individuals with ADHD often struggle with impulse control, which could be exacerbated by gamified features. By linking our design choices to psychological theories, we can ensure that our application supports positive health behaviours rather than undermining them. As mentioned above we review the different user groups of our target audience and as such consider the safety requirements of elderly and disabled users, and the behavioural risks faced by younger users. This comprehensive approach fosters inclusivity throughout our design process.
By consistently identifying ethical issues, we uncovered critical elements relevant to our diverse audience early on, such as the potential for electrocution associated with using the physical water bottle, which might have gone undetected until too late. Throughout the design process, we faced challenges in addressing ethical concerns, particularly when balancing user engagement alongside safety. For instance, while implementing gamification features, we initially overlooked the potential for misuse. On reflection we internally discussed this as a team to reassess our design choices and integrate safeguards, ensuring that user health was prioritised over engagement metrics.

## References
Tonsaker, T., Bartlett, G. and Cvetan Trpkov (2014) ‘Health information on the Internet: Gold mine or minefield?’, Canadian Family Physician, 60(5), p. 407. Available at: https://pmc.ncbi.nlm.nih.gov/articles/PMC4020634/.
