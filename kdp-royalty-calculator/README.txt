FREE AMAZON KDP PAPERBACK ROYALTY AND 50%-TRAP PROFIT CALCULATOR
Folder: kdp-royalty-calculator/
Part of: Free Tools from 2 Broke Yoopers (https://2brokeyoopers.github.io/tools/)

WHAT THIS TOOL DOES
- Instant interactive US Amazon.com paperback print cost and royalty calculator for indie authors.
- Highlights Amazon's 50% vs 60% paperback royalty cliff ($9.98 earns 50% minus print cost, $9.99+ earns 60% minus print cost) with a clear side-by-side comparison whenever the user enters a list price below $9.99.
- Calculates US Print Cost, Direct Amazon Royalty, Expanded Distribution Royalty (40% minus print cost), Direct Minimum List Price, Expanded Distribution Minimum List Price, and a quick price ladder.
- 100% browser-local and self-contained. Zero external CDN scripts, zero external fonts, zero backend, zero tracking.

EXACT US AMAZON.COM FORMULAS IMPLEMENTED
- Black and White Regular Trim (<= 6.12 in x 9 in):
  * 24 to 108 pages: flat $2.30
  * 110+ pages: $1.00 + ($0.012 x pages)
- Black and White Large Trim (> 6.12 in wide or > 9 in tall, e.g. 8.5 x 11):
  * 24 to 108 pages: flat $2.84
  * 110+ pages: $1.00 + ($0.017 x pages)
- Standard Color (72 to 600 pages):
  * Regular: $1.00 + ($0.0255 x pages)
  * Large:   $1.00 + ($0.0402 x pages)
- Premium Color (24 to 828 pages):
  * 24 to 40 pages: flat $3.60 (Regular) / $4.20 (Large)
  * 42+ pages: $1.00 + ($0.065 x pages) (Regular) / $1.00 + ($0.080 x pages) (Large)
- Direct US Royalty: 50% of list price minus print cost for prices < $9.99, 60% minus print cost for prices >= $9.99.
- Expanded Distribution (US): 40% of list price minus print cost.

HOW TO RUN VERIFICATION
Run the shared verification suite in the sibling tool folder:
  py ..\emergency-fridge-card\verify_tools.py

Expected result: all HTML/JS checks, banned punctuation checks, CDN checks, KDP math unit tests, and visual renders PASS with exit code 0.
