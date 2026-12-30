# Trip splitter

## Brief

Friends divide shared trip expenses and see who owes whom, with transparent calculations.

## How it works

Create a trip, add participants and expenses, assign shares, then show a settlement summary.

## Stories

- Add participants and expenses in a chosen currency.
- Split equally or set custom shares.
- Correct or remove an expense.
- Show a settlement summary that balances to the total.

## Gotchas

- Define rounding behavior and make any remainder visible.
- Keep currency conversion out of scope unless rates and timestamps are supplied.
- Never send payment or invite people without an explicit user action.

## Done when

The settlement totals balance and deterministic calculation tests cover equal, custom, and rounding cases.
