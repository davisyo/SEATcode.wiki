# TEST CASES DOCUMENTATION

In this section the 4 designed test cases will be documented using the IEEE289 Standard:

## TEST CASE 1

* **Identifier**: test_case1_boundaries
* **Description**: In this test case two rovers will try to move beyond the boundaries of the plateau, both horizontally and vertically
* **Input specifications**:  
    > 9 4  
    > 2 3 E  
    > M M R M M L L M  
    > 5 0 S  
    > M M L M M M L M M M R M M M

* **Ouput specifications**:
    * Expected output: 
        > 4 2 N  
        > 9 3 E
    * Messages: none

## TEST CASE 2

* **Identifier**: test_case2_emptyfile
* **Description**: In this test case the app will be run with an empty input file
* **Input specifications**:  
    > 

* **Ouput specifications**:
    * Expected output: Error
    * Messages: > "The input file is empty"

