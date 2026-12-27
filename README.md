# APD paint coverage calculator

A practical, standalone quantity estimator for painting homes, apartments and other buildings. It runs offline in a browser; it does not collect measurements or contact a server.

## Use the calculator

1. Open [calculator.html](calculator.html) in this repository, choose **Download raw file**, and save it locally.
2. Open the saved HTML file in your browser. No installation or account is required to run it.
3. Enter gross surface area, openings to exclude, number of coats, the chosen product's coverage rate in square metres per litre per coat, and an extra paint allowance.
4. Calculate litres, then round up to available tin sizes. Calculate separate products, primers, colours and ceiling finishes individually.

For rectangular rooms, gross wall area = 2 × (length + width) × height. Ceiling area = length × width. All dimensions are metres; openings are square metres. Do not subtract openings you intend to paint.

## Formula and worked examples

Litres = (gross area − openings) × coats ÷ coverage × (1 + allowance/100).

| Gross area (m²) | Openings (m²) | Coats | Coverage (m²/L) | Allowance | Estimated litres |
|---:|---:|---:|---:|---:|---:|
| 40 | 5 | 2 | 12 | 10% | 6.42 |
| 20 | 0 | 1 | 10 | 0% | 2.00 |
| 30 | 4 | 2 | 8 | 15% | 7.48 |

The calculator rounds up to the nearest hundredth of a litre and rejects invalid inputs. The defaults are illustrative assumptions, not product measurements. Use the paint manufacturer's current technical data sheet. Porosity, texture, application method and colour changes can affect actual coverage. This is planning guidance rather than a quote or product certification.

Created 27 December 2026 by [Advanced Painting And Decorating Pty Ltd (APD)](https://www.apdrenovations.com.au/), Sydney, Australia, as an educational resource for planning painting work. No private project or customer data is included.
