NivaranIQ – Testing Documentation

1. Testing Overview

NivaranIQ includes a built-in test suite to verify the basic functionality of its grievance analysis prototype.

Latest recorded test result: 9/9 tests passed.

2. Test Cases and Results

No.| Test Case| Expected Result| Status
1| Complaint classification| Correct category identification| PASS
2| Sanitation classification| Sanitation category identified| PASS
3| Pension classification| Pension category identified| PASS
4| High priority detection| High priority identified| PASS
5| Text normalization| Text normalized correctly| PASS
6| Duplicate similarity| Similarity calculation works| PASS
7| Empty text similarity| Empty text handled safely| PASS
8| HTML escaping| HTML content escaped| PASS
9| Sample dataset| Demo dataset available| PASS

3. Test Summary

- Total test cases: 9
- Passed: 9
- Failed: 0
- Reported pass rate: 100%

These results are from the prototype's built-in test runner.

4. Manual Testing

The following interface areas were checked manually:

- Dashboard display
- Complaint analysis
- Root-cause insights
- Preventive action recommendations
- Testing interface

5. Known Limitations

- Classification is keyword/rule-based.
- Similar complaint detection may produce false positives.
- Root-cause patterns are indicative, not confirmed facts.
- Demo records are fictional.
- No live government database or CM Helpline 181 integration exists.
- Hindi interface translation is not yet implemented.

6. Future Testing

Future validation should include:

- Larger and diverse anonymized datasets
- Hindi and English complaint testing
- Precision, recall and F1-score evaluation
- Duplicate detection accuracy
- Human review of root-cause recommendations
- Security and accessibility testing

7. Conclusion

The current prototype passes all nine built-in functional checks. Further validation with authorized, anonymized real-world data and human review is required before deployment in a public-service environment.
