# connecting-your-distinct-business-communities-Project Title
Connecting Your District Business Communities
Objective
To connect local businesses with the BeLinkedIn Community, understand their business challenges, encourage digital networking, and collect business information.
Technologies Used
Python
Google Forms
Microsoft Excel
GitHub
Sample Python Program
# Connecting Your District Business Communities

businesses = []

n = int(input("Enter number of businesses: "))

for i in range(n):
    print(f"\nBusiness {i+1}")
    name = input("Business Name: ")
    owner = input("Owner Name: ")
    category = input("Business Category: ")
    phone = input("Phone Number: ")

    businesses.append({
        "Name": name,
        "Owner": owner,
        "Category": category,
        "Phone": phone
    })

print("\nCollected Business Details")
print("-" * 40)

for b in businesses:
    print(f"Business Name : {b['Name']}")
    print(f"Owner         : {b['Owner']}")
    print(f"Category      : {b['Category']}")
    print(f"Phone         : {b['Phone']}")
    print("-" * 40)
This program collects business details and displays them. It is suitable as a simple Python project for the Connecting Your District Business Communities activity.