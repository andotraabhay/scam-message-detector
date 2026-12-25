# Scam Message Checker

A simple web app that checks a message for common scam signs, gives a risk score and suggests what to do.

## Features
- Paste any message and check it instantly
- Risk score from 0 to 100 (Low, Medium or High)
- Shows why the message is risky and what to do
- Runs in the browser; the code does not save or send your message

## How it works
1. **Detect:** the message is compared with a list of rules
2. **Score:** points of all matching rules are added (maximum 100)
3. **Decide:** 60 or more is High, 20 to 59 is Medium, below 20 is Low
4. **Suggest:** each match shows a reason and an action

## Rules
| Warning sign | Points |
|---|---|
| Asks to share a code, OTP (One-Time Password), password or PIN (Personal Identification Number) | 60 |
| Mentions gift cards | 50 |
| Mentions OTP | 30 |
| Asks to click, verify or log in | 25 |
| Creates urgency | 20 |
| Promises a prize, refund or cashback | 20 |

## Example
`Urgent! Verify your password now.` gives **Medium risk (45/100)**: urgency (20) + verify (25).

## Run it
Download `index.html` and open it in any browser. No installation needed.

## Built with
HTML (HyperText Markup Language), CSS (Cascading Style Sheets) and JavaScript. Built with help from an AI (Artificial Intelligence) assistant.

## Limitations
- Works only on English wording covered by the rules
- Can miss scams that are worded differently
- Can wrongly flag safe messages
- A low score does not prove a message is safe

## Future improvements
- Add more rules, such as fake KYC (Know Your Customer) messages
- Test with a set of safe and scam messages and report the results
