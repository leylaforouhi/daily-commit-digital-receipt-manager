import json
from datetime import datetime
from pathlib import Path

DATA_FILE = Path("receipts.json")


def load_receipts():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load receipt data. Starting with an empty list.")
        return []


def save_receipts(receipts):
    DATA_FILE.write_text(
        json.dumps(receipts, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def valid_date(value):
    try:
        datetime.strptime(value, "%Y-%m-%d")
        return True
    except ValueError:
        return False


def add_receipt(receipts):
    store = input("Store name: ").strip()
    description = input("Purchase description: ").strip()
    category = input("Category: ").strip()
    date = input("Purchase date (YYYY-MM-DD): ").strip()
    amount_text = input("Amount: ").strip()

    if not store or not description:
        print("Store and purchase description are required.")
        return

    if not valid_date(date):
        print("Invalid date format.")
        return

    try:
        amount = float(amount_text)
        if amount <= 0:
            raise ValueError
    except ValueError:
        print("Amount must be a positive number.")
        return

    next_id = max(
        (item.get("id", 0) for item in receipts),
        default=0
    ) + 1

    receipts.append({
        "id": next_id,
        "store": store,
        "description": description,
        "category": category or "Uncategorized",
        "date": date,
        "amount": round(amount, 2)
    })

    save_receipts(receipts)
    print("Receipt saved successfully.")


def list_receipts(receipts):
    if not receipts:
        print("No receipts found.")
        return

    for item in sorted(receipts, key=lambda x: x.get("date", ""), reverse=True):
        print(
            f"[{item.get('id')}] {item.get('date')} | "
            f"{item.get('store')} | {item.get('description')} | "
            f"{item.get('amount', 0):.2f}"
        )


def search_receipts(receipts):
    keyword = input("Search store or description: ").strip().lower()

    if not keyword:
        print("Search term cannot be empty.")
        return

    results = [
        item for item in receipts
        if keyword in item.get("store", "").lower()
        or keyword in item.get("description", "").lower()
    ]

    if not results:
        print("No matching receipts found.")
        return

    for item in results:
        print(
            f"[{item.get('id')}] {item.get('date')} | "
            f"{item.get('store')} | {item.get('description')} | "
            f"{item.get('amount', 0):.2f}"
        )


def show_total(receipts):
    total = sum(
        item.get("amount", 0)
        for item in receipts
        if isinstance(item.get("amount"), (int, float))
    )
    print(f"Total recorded spending: {total:.2f}")


def show_category_totals(receipts):
    if not receipts:
        print("No receipt data available.")
        return

    totals = {}

    for item in receipts:
        category = item.get("category", "Uncategorized")
        amount = item.get("amount", 0)

        if isinstance(amount, (int, float)):
            totals[category] = totals.get(category, 0) + amount

    print("\nSpending by category:")
    for category, amount in sorted(totals.items()):
        print(f"{category}: {amount:.2f}")


def delete_receipt(receipts):
    list_receipts(receipts)

    try:
        receipt_id = int(input("Enter receipt ID to delete: "))
    except ValueError:
        print("Please enter a valid ID.")
        return

    updated = [
        item for item in receipts
        if item.get("id") != receipt_id
    ]

    if len(updated) == len(receipts):
        print("Receipt not found.")
        return

    receipts[:] = updated
    save_receipts(receipts)
    print("Receipt deleted successfully.")


def main():
    receipts = load_receipts()

    while True:
        print("\n=== Digital Receipt Manager ===")
        print("1. Add receipt")
        print("2. List receipts")
        print("3. Search receipts")
        print("4. Show total spending")
        print("5. Spending by category")
        print("6. Delete receipt")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_receipt(receipts)
        elif choice == "2":
            list_receipts(receipts)
        elif choice == "3":
            search_receipts(receipts)
        elif choice == "4":
            show_total(receipts)
        elif choice == "5":
            show_category_totals(receipts)
        elif choice == "6":
            delete_receipt(receipts)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Try again.")


if __name__ == "__main__":
    main()
