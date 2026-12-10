The Code:

// # final-project-NFL-field-pass-Generator
// By: Christian Fox 12/4/2026
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
    string name;
    string favoriteTeam;
    int age = 0;
    char seasonTicketHolder;
    char accompaniedByAdult;
    char choice;
    double fieldPassPrice = 0.0;
    double totalPrice = 0.0;
    const int MIN_AGE = 18;
    int totalApplicants = 0;
    int approvedApplicants = 0;
    int deniedApplicants = 0;

    cout << fixed << setprecision(2);

    cout << "========================================" << endl;
    cout << "   NFL FIELD PASS ELIGIBILITY SYSTEM" << endl;
    cout << "========================================" << endl;

    do
    {
        // Reset membership and accompaniment variables
        seasonTicketHolder = 'N';
        accompaniedByAdult = 'N';

        // Collect applicant information
        cout << "Enter applicant's full name: ";
        getline(cin >> ws, name);

        cout << "Enter your favorite NFL team: ";
        getline(cin, favoriteTeam);

        // Determine field pass add-on price
        if (favoriteTeam == "Baltimore Ravens")
        {
            fieldPassPrice = 150.00;
        }
        else if (favoriteTeam == "Washington Commanders")
        {
            fieldPassPrice = 125.00;
        }
        else if (favoriteTeam == "Dallas Cowboys")
        {
            fieldPassPrice = 250.00;
        }
        else if (favoriteTeam == "Philadelphia Eagles")
        {
            fieldPassPrice = 175.00;
        }
        else if (favoriteTeam == "Kansas City Chiefs")
        {
            fieldPassPrice = 200.00;
        }
        else
        {
            fieldPassPrice = 150.00;
        }

        do
        {
            cout << "Enter your age: ";
            cin >> age;

            if (age < 0 || age > 120)
            {
                cout << "Invalid age. Please try again." << endl;
            }

        } while (age < 0 || age > 120);

        if (age < MIN_AGE)
        {
            do
            {
                cout << "Are you accompanied by an adult "
                     << "who is 18 or older? (Y/N): ";
                cin >> accompaniedByAdult;

                if (accompaniedByAdult != 'Y' &&
                    accompaniedByAdult != 'y' &&
                    accompaniedByAdult != 'N' &&
                    accompaniedByAdult != 'n')
                {
                    cout << "Invalid choice. Enter Y or N."
                         << endl;
                }

            } while (accompaniedByAdult != 'Y' &&
                     accompaniedByAdult != 'y' &&
                     accompaniedByAdult != 'N' &&
                     accompaniedByAdult != 'n');
        }
        else
        {
            do
            {
                cout << "Are you a season ticket holder? (Y/N): ";
                cin >> seasonTicketHolder;

                if (seasonTicketHolder != 'Y' &&
                    seasonTicketHolder != 'y' &&
                    seasonTicketHolder != 'N' &&
                    seasonTicketHolder != 'n')
                {
                    cout << "Invalid choice. Enter Y or N."
                         << endl;
                }

            } while (seasonTicketHolder != 'Y' &&
                     seasonTicketHolder != 'y' &&
                     seasonTicketHolder != 'N' &&
                     seasonTicketHolder != 'n');
        }

        totalApplicants++;

        // Display applicant information
        cout << "========== APPLICATION RESULTS ==========" << endl;
        cout << "Applicant: " << name << endl;
        cout << "Favorite team: " << favoriteTeam << endl;
        cout << "Age: " << age << endl;

        if (age < MIN_AGE)
        {
            cout << "Accompanied by an adult: "
                 << accompaniedByAdult << endl;
        }
        else
        {
            cout << "Season ticket holder: "
                 << seasonTicketHolder << endl;
        }

        // Determine field pass eligibility
        if ((age >= MIN_AGE &&
            (seasonTicketHolder == 'Y' ||
             seasonTicketHolder == 'y')) ||
            (age < MIN_AGE &&
            (accompaniedByAdult == 'Y' ||
             accompaniedByAdult == 'y')))
        {
            cout << "\nCongratulations, " << name << "!" << endl;
            cout << "You have been awarded an NFL field pass!"
                 << endl;

            approvedApplicants++;

            totalPrice += fieldPassPrice;

            // Display field pass pricing
            cout << "========== FIELD PASS PRICING ==========" << endl;
            cout << "NFL team: " << favoriteTeam << endl;
            cout << "Field pass add-on: $" << fieldPassPrice << endl;
            cout << "Current total price: $" << totalPrice << endl;

            cout << "Enjoy your " << favoriteTeam << " game!"
                 << endl;
        }
        else
        {
            cout << "Sorry, " << name << "." << endl;
            cout << "You do not qualify for an NFL field pass."
                 << endl;

            deniedApplicants++;

            // Display reasons for denial
            cout << "Requirements not met:" << endl;

            if (age < MIN_AGE)
            {
                cout << "- Applicants under 18 must be "
                     << "accompanied by an adult." << endl;
            }
            else
            {
                cout << "- Adult applicants must be "
                     << "season ticket holders." << endl;
            }
        }

        do
        {
            cout << "Would you like to enter another applicant? (Y/N): ";
            cin >> choice;

            if (choice != 'Y' && choice != 'y' &&
                choice != 'N' && choice != 'n')
            {
                cout << "Invalid choice. Enter Y or N." << endl;
            }

        } while (choice != 'Y' && choice != 'y' &&
                 choice != 'N' && choice != 'n');

    } while (choice == 'Y' || choice == 'y');

    // Display final application summary
    cout << "========== FINAL SUMMARY ==========" << endl;
    cout << "Total applicants: " << totalApplicants << endl;
    cout << "Field passes awarded: " << approvedApplicants << endl;
    cout << "Applications denied: " << deniedApplicants << endl;
    cout << "Total cost of field passes: $" << totalPrice << endl;

    cout << "Thank you for using the NFL Field Pass System!"
         << endl;

    return 0;
}



//# final-project-NFL-field-pass
// By: Christian Fox 12/4/2026
// Made for NFL fans that want a clear and straight forward way for getting a field pass. (Does not include family or friends of coaches or players or the media crews that have special credentials}
// Course tops included are: Repetition structures, Decisions and input
validation and data imput, and expressions. 
// The topics I chose work together because the three course topics allow the program to collect applicant information, determine eligibility, and repeat the process for multiple applicants.
The program is for a sperate site that determines whether a person get awarded a field pass for an NFL game.


Word doc link:
https://1drv.ms/w/c/13B099916D468FC0/IQDU6OTwBMKrRro_JvlNJj-YARXKIw1IMcjnEWp5WA-HWaI?e=Wb9NMC


Website link:
https://mellifluous-lebkuchen-89c95d.netlify.app)
file:///C:/Users/Chris/Downloads/nfl-field-pass%20(1).html

Project PowerPoint link:
https://1drv.ms/p/c/13B099916D468FC0/IQBsnqdxbd_FRZdw9rg-UKzkAXuUncY1492qE3c6Mmyaqvc?e=6wf7BW
