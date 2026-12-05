#include <stdio.h>
#include <string.h>


#define ID_LEN 50
#define NME_LEN 50
#define GENDR_LEN 10
#define CRSE_CODE_LEN 20
#define CRSE_DESC_LEN 20
#define ASST_LABL_LEN 30

int main() {
   
    const int UNT_PR_SUB = 3;
    const int MIN_YR_LEVL = 1;
    const int MAX_YR_LEVL = 5;
    const int MIN_SUB = 1;
    const int MAX_SUB = 12;
    const int MIN_CRSE_CHCE = 1;
    const int MAX_CRSE_CHCE = 8;
    const int MIN_ASST_CHCE = 1;
    const int MAX_ASST_CHCE = 4;
    const double MIN_AMT = 0.0;

 
    const double PRELIM_ASST_RT = 0.53;
    const double MIDTERM_ASST_RT = 0.64;
    const double SEMIFINAL_ASST_RT = 0.75;
    const double FINAL_ASST_RT = 1.00;

   
    const double C1_TUITN = 356.75, C1_REG = 545.00, C1_MISC = 1000.45, C1_LAB = 1900.75;
    const double C2_TUITN = 357.75, C2_REG = 550.00, C2_MISC = 1050.35, C2_LAB = 1920.20;
    const double C3_TUITN = 345.94, C3_REG = 555.00, C3_MISC = 1100.25, C3_LAB = 1939.65;
    const double C4_TUITN = 312.62, C4_REG = 560.00, C4_MISC = 1150.15, C4_LAB = 1959.10;
    const double C5_TUITN = 378.44, C5_REG = 565.00, C5_MISC = 1200.05, C5_LAB = 1978.55;
    const double C6_TUITN = 326.11, C6_REG = 570.00, C6_MISC = 1249.95, C6_LAB = 1998.00;
    const double C7_TUITN = 310.45, C7_REG = 610.00, C7_MISC = 1299.85, C7_LAB = 2017.45;
    const double C8_TUITN = 399.79, C8_REG = 624.00, C8_MISC = 1349.75, C8_LAB = 2036.90;

    char stud_Id[ID_LEN];
    char frst_Nme[NME_LEN];
    char lst_Nme[NME_LEN];
    char mid_Nme[NME_LEN];
    char gendr[GENDR_LEN];
    int crse_Chce = 0;
    int yr_Levl = 0;
    int num_Sub = 0;
    int asst_Chce = 0;
    double amt_Tendrd = 0.0;
    
    char crse_Code[CRSE_CODE_LEN];
    char crse_Desc[CRSE_DESC_LEN];
    char asst_Labl[ASST_LABL_LEN];
    double tuitn_Rt = 0.0;
    double reg_Fee = 0.0;
    double misc_Fee = 0.0;
    double lab_Fee = 0.0;

    int tot_Unts = 0;
    double tot_Tuitn = 0.0;
    double tot_Fees = 0.0;

    double prelim_Asst = 0.0;
    double midterm_Asst = 0.0;
    double semifinal_Asst = 0.0;
    double final_Asst = 0.0;

    double amt_To_Pay = 0.0;
    double chnge_Amt = 0.0;
    double rem_Bal = 0.0;

   
    printf("Cebu Technological University - Main Campus\n");
    printf("Student's Accounting System\n\n");

  
    printf("ID #: ");
    scanf("%s", stud_Id);

    printf("Firstname: ");
    scanf(" %[^\n]", frst_Nme);

    printf("Lastname: ");
    scanf(" %[^\n]", lst_Nme);

    printf("Middlename: ");
    scanf(" %[^\n]", mid_Nme);

    printf("Gender (M/F): ");
    scanf("%s", gendr);

    if (strcmp(gendr, "M") != 0 && strcmp(gendr, "F") != 0 &&
        strcmp(gendr, "m") != 0 && strcmp(gendr, "f") != 0) {
        printf("Sorry. Gender '%s' is invalid. Please check your data.\n", gendr);
        getch();
        return 0;
    }

    printf("\nAvailable Courses:\n");
    printf("1 - Code1 (BSIT)\n");
    printf("2 - Code2 (BSHM)\n");
    printf("3 - Code3 (BSED)\n");
    printf("4 - Code4 (COMPE)\n");
    printf("5 - Code5 (BSCE)\n");
    printf("6 - Code6 (BSEE)\n");
    printf("7 - Code7 (BSME)\n");
    printf("8 - Code8 (BSIE)\n");
    printf("Select Course [%d-%d]: ", MIN_CRSE_CHCE, MAX_CRSE_CHCE);

    if (scanf("%d", &crse_Chce) != 1 || crse_Chce < MIN_CRSE_CHCE || crse_Chce > MAX_CRSE_CHCE) {
        printf("Sorry. Course Choice is invalid. Please check your data.\n");
        getch();
        return 0;
    }

    if (crse_Chce == 1) {
        strcpy(crse_Code, "Code1");
        strcpy(crse_Desc, "BSIT");
        tuitn_Rt = C1_TUITN; reg_Fee = C1_REG; misc_Fee = C1_MISC; lab_Fee = C1_LAB;
    } else if (crse_Chce == 2) {
        strcpy(crse_Code, "Code2");
        strcpy(crse_Desc, "BSHM");
        tuitn_Rt = C2_TUITN; reg_Fee = C2_REG; misc_Fee = C2_MISC; lab_Fee = C2_LAB;
    } else if (crse_Chce == 3) {
        strcpy(crse_Code, "Code3");
        strcpy(crse_Desc, "BSED");
        tuitn_Rt = C3_TUITN; reg_Fee = C3_REG; misc_Fee = C3_MISC; lab_Fee = C3_LAB;
    } else if (crse_Chce == 4) {
        strcpy(crse_Code, "Code4");
        strcpy(crse_Desc, "COMPE");
        tuitn_Rt = C4_TUITN; reg_Fee = C4_REG; misc_Fee = C4_MISC; lab_Fee = C4_LAB;
    } else if (crse_Chce == 5) {
        strcpy(crse_Code, "Code5");
        strcpy(crse_Desc, "BSCE");
        tuitn_Rt = C5_TUITN; reg_Fee = C5_REG; misc_Fee = C5_MISC; lab_Fee = C5_LAB;
    } else if (crse_Chce == 6) {
        strcpy(crse_Code, "Code6");
        strcpy(crse_Desc, "BSEE");
        tuitn_Rt = C6_TUITN; reg_Fee = C6_REG; misc_Fee = C6_MISC; lab_Fee = C6_LAB;
    } else if (crse_Chce == 7) {
        strcpy(crse_Code, "Code7");
        strcpy(crse_Desc, "BSME");
        tuitn_Rt = C7_TUITN; reg_Fee = C7_REG; misc_Fee = C7_MISC; lab_Fee = C7_LAB;
    } else if (crse_Chce == 8) {
        strcpy(crse_Code, "Code8");
        strcpy(crse_Desc, "BSIE");
        tuitn_Rt = C8_TUITN; reg_Fee = C8_REG; misc_Fee = C8_MISC; lab_Fee = C8_LAB;
    }

    printf("Year Level: ");
    if (scanf("%d", &yr_Levl) != 1 || yr_Levl < MIN_YR_LEVL || yr_Levl > MAX_YR_LEVL) {
        printf("Sorry. Year Level %d is invalid. Please check your data.\n", yr_Levl);
        getch();
        return 0;
    }

    printf("Number of subjects enrolled: ");
    if (scanf("%d", &num_Sub) != 1 || num_Sub < MIN_SUB || num_Sub > MAX_SUB) {
        printf("Sorry. Only positive number (%d-%d) will be accepted. Please check your data.\n", MIN_SUB, MAX_SUB);
        getch();
        return 0;
    }

  
    tot_Unts = num_Sub * UNT_PR_SUB;
    tot_Tuitn = tot_Unts * tuitn_Rt;
    tot_Fees = tot_Tuitn + reg_Fee + misc_Fee + lab_Fee;

    prelim_Asst = tot_Fees * PRELIM_ASST_RT;
    midterm_Asst = tot_Fees * MIDTERM_ASST_RT;
    semifinal_Asst = tot_Fees * SEMIFINAL_ASST_RT;
    final_Asst = tot_Fees * FINAL_ASST_RT;

   
    printf("Fee Breakdown\n");
    printf("Course Code        : %s\n", crse_Code);
    printf("Course Description : %s\n", crse_Desc);
    printf("Total Units        : %d\n", tot_Unts);
    printf("Tuition per Unit   : %.2f\n", tuitn_Rt);
    printf("Total Tuition      : %.2f\n", tot_Tuitn);
    printf("Registration Fee   : %.2f\n", reg_Fee);
    printf("Miscellaneous Fee  : %.2f\n", misc_Fee);
    printf("Laboratory Fee     : %.2f\n", lab_Fee);
    printf("Total Fees         : %.2f\n", tot_Fees);

    printf("\nAssessment Summary\n");
    printf("1 - Prelim Assessment (53%%)     : %.2f\n", prelim_Asst);
    printf("2 - Midterm Assessment (64%%)    : %.2f\n", midterm_Asst);
    printf("3 - Semi-Final Assessment (75%%) : %.2f\n", semifinal_Asst);
    printf("4 - Final Assessment (100%%)     : %.2f\n", final_Asst);

    printf("\nAssessment to Pay [%d-%d]: ", MIN_ASST_CHCE, MAX_ASST_CHCE);
    if (scanf("%d", &asst_Chce) != 1 || asst_Chce < MIN_ASST_CHCE || asst_Chce > MAX_ASST_CHCE) {
        printf("Sorry. Assessment choice is invalid. Please check your data.\n");
        getch();
        return 0;
    }

    if (asst_Chce == 1) {
        amt_To_Pay = prelim_Asst;
        strcpy(asst_Labl, "Prelim Assessment");
    } else if (asst_Chce == 2) {
        amt_To_Pay = midterm_Asst;
        strcpy(asst_Labl, "Midterm Assessment");
    } else if (asst_Chce == 3) {
        amt_To_Pay = semifinal_Asst;
        strcpy(asst_Labl, "Semi-Final Assessment");
    } else if (asst_Chce == 4) {
        amt_To_Pay = final_Asst;
        strcpy(asst_Labl, "Final Assessment");
    }

    printf("Amount Tendered: ");
    if (scanf("%lf", &amt_Tendrd) != 1 || amt_Tendrd <= MIN_AMT) {
        printf("Only positive number will be accepted, otherwise, display appropriate message and exit.\n");
        getch();
        return 0;
    }

    if (amt_Tendrd < tot_Fees) {
        printf("Sorry. Amount tendered must not be less than the Total Fees (%.2f). Please check your data.\n", tot_Fees);
        getch();
        return 0;
    }

    chnge_Amt = amt_Tendrd - amt_To_Pay;
    rem_Bal = tot_Fees - amt_To_Pay;

    printf("                 OFFICIAL RECEIPT                 \n");
    printf("Cebu Technological University - Main Campus\n");
    printf("ID #              : %s\n", stud_Id);
    printf("Name              : %s, %s %s\n", lst_Nme, frst_Nme, mid_Nme);
    printf("Gender            : %s\n", gendr);
    printf("Course            : %s (%s)\n", crse_Code, crse_Desc);
    printf("Year Level        : %d\n", yr_Levl);
    printf("No. of Subjects   : %d\n", num_Sub);
    printf("Total Units       : %d\n", tot_Unts);
  
    printf("Total Fees        : Php %.2f\n", tot_Fees);
    printf("Payment For       : %s\n", asst_Labl);
    printf("Amount Due        : Php %.2f\n", amt_To_Pay);
    printf("Amount Tendered   : Php %.2f\n", amt_Tendrd);
    printf("Change            : Php %.2f\n", chnge_Amt);
    printf("Remaining Balance : Php %.2f\n", rem_Bal);

    return 0;
}

