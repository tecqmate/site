---
layout: post
title: "Import Landed Cost Calculator: Formula, Worksheet and a Worked Example"
description: "Work out what an imported product really costs per unit. Use the free landed cost calculator, learn the formula (goods, freight, insurance, duty, import tax and handling), see a worked example and avoid the costs most first-time importers forget."
date: 2027-01-05
tags: ["landed-cost", "import-export", "calculator", "pricing", "india-sourcing", "import-costs", "trade"]
topic: trade
read_mins: 6
audience: "Importers and small businesses that need to price a product bought from an overseas supplier"
---

The supplier's price per unit is only the start. By the time a product reaches your warehouse, you have also paid for freight, insurance, customs duty, import tax, port and broker charges, and often inland delivery. The total, divided by the number of units, is your **landed cost**, and it is the number you should use to set your selling price.

This guide gives you the formula, a free calculator and a worked example. Rates and rules vary by country and product, so you enter your own figures.

## Quick answer

**Landed cost per unit = total of all costs to get the goods to your warehouse, divided by the number of units.** The total includes the goods, freight, insurance, customs duty, import tax (if you cannot reclaim it), port and broker fees, inland transport and any other charges.

## Landed cost calculator

<div id="lc-calc" class="card card-body my-4" markdown="0">
  <p class="fw-bold mb-3">Estimate your landed cost</p>
  <div class="row g-3">
    <div class="col-md-6">
      <label for="lc-qty" class="form-label">Quantity (units)</label>
      <input id="lc-qty" type="number" min="1" step="1" value="1000" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-price" class="form-label">Supplier price per unit (in your currency)</label>
      <input id="lc-price" type="number" min="0" step="0.01" value="2.50" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-freight" class="form-label">International freight (total)</label>
      <input id="lc-freight" type="number" min="0" step="0.01" value="600" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-ins" class="form-label">Insurance (% of goods value)</label>
      <input id="lc-ins" type="number" min="0" step="0.01" value="0.5" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-duty" class="form-label">Customs duty rate (%)</label>
      <input id="lc-duty" type="number" min="0" step="0.01" value="5" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-tax" class="form-label">Import tax rate, such as VAT or GST (%)</label>
      <input id="lc-tax" type="number" min="0" step="0.01" value="20" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-fees" class="form-label">Port, broker and handling fees (total)</label>
      <input id="lc-fees" type="number" min="0" step="0.01" value="250" class="form-control">
    </div>
    <div class="col-md-6">
      <label for="lc-inland" class="form-label">Inland delivery and other costs (total)</label>
      <input id="lc-inland" type="number" min="0" step="0.01" value="150" class="form-control">
    </div>
    <div class="col-12">
      <div class="form-check">
        <input id="lc-recover" type="checkbox" class="form-check-input">
        <label for="lc-recover" class="form-check-label">I can reclaim the import tax (leave it out of the cost)</label>
      </div>
    </div>
  </div>
  <div id="lc-result" class="alert alert-info mt-3 mb-0" role="status"></div>
</div>

<script>
(function () {
  var ids = ['lc-qty', 'lc-price', 'lc-freight', 'lc-ins', 'lc-duty', 'lc-tax', 'lc-fees', 'lc-inland', 'lc-recover'];
  var el = {};
  for (var i = 0; i < ids.length; i++) { el[ids[i]] = document.getElementById(ids[i]); }
  var out = document.getElementById('lc-result');
  if (!out) { return; }

  function num(id) {
    var v = parseFloat(el[id].value);
    return (isNaN(v) || v < 0) ? 0 : v;
  }
  function money(x) { return x.toFixed(2); }

  function update() {
    var qty = num('lc-qty');
    if (qty < 1) { out.textContent = 'Enter a quantity of at least 1.'; return; }
    var goods = qty * num('lc-price');
    var freight = num('lc-freight');
    var insurance = goods * num('lc-ins') / 100;
    var customsValue = goods + freight + insurance;
    var duty = customsValue * num('lc-duty') / 100;
    var tax = (customsValue + duty) * num('lc-tax') / 100;
    var taxCost = el['lc-recover'].checked ? 0 : tax;
    var fees = num('lc-fees');
    var inland = num('lc-inland');
    var total = goods + freight + insurance + duty + taxCost + fees + inland;
    var perUnit = total / qty;
    var unitPrice = num('lc-price');
    var extra = unitPrice > 0 ? ((perUnit / unitPrice - 1) * 100) : 0;

    var html = '<p class="fw-bold mb-1">Landed cost per unit: ' + money(perUnit) + '</p>' +
      '<p class="mb-2">Total landed cost: ' + money(total) + '</p>' +
      '<ul class="mb-2">' +
      '<li>Goods: ' + money(goods) + '</li>' +
      '<li>Freight: ' + money(freight) + '</li>' +
      '<li>Insurance: ' + money(insurance) + '</li>' +
      '<li>Customs duty: ' + money(duty) + '</li>' +
      '<li>Import tax: ' + money(tax) + (el['lc-recover'].checked ? ' (reclaimed, not included)' : '') + '</li>' +
      '<li>Port, broker and handling: ' + money(fees) + '</li>' +
      '<li>Inland delivery and other: ' + money(inland) + '</li>' +
      '</ul>';
    if (unitPrice > 0) {
      html += '<p class="mb-2">That is ' + extra.toFixed(1) + '% above the supplier price per unit.</p>';
    }
    html += '<p class="small mb-0">This is an estimate. Customs valuation, duty and tax rules differ by country and product, so confirm them with your customs broker.</p>';
    out.innerHTML = html;
  }

  for (var j = 0; j < ids.length; j++) {
    el[ids[j]].addEventListener('input', update);
    el[ids[j]].addEventListener('change', update);
  }
  update();
})();
</script>

## The formula

| Step | Calculation |
| --- | --- |
| 1. Goods value | Quantity × supplier price per unit |
| 2. Insurance | Goods value × insurance rate |
| 3. Customs value | Goods value + international freight + insurance (in many countries; some use a different basis) |
| 4. Customs duty | Customs value × duty rate |
| 5. Import tax | (Customs value + duty) × tax rate, if your country charges it this way |
| 6. Other costs | Port, broker, handling, inland delivery, inspection, testing, bank and currency charges |
| 7. Total landed cost | Goods + freight + insurance + duty + import tax (if you cannot reclaim it) + other costs |
| 8. Landed cost per unit | Total landed cost ÷ quantity |

Two points matter here:

- **Customs value** is defined by each country's customs rules. Many countries base it on the goods plus freight and insurance to the border, which is why your Incoterm affects it. See our [Incoterms decision tree]({{ '/2026/12/14/incoterms-decision-tree-imports-from-india-which-term-to-choose/' | relative_url }}).
- **Import tax** such as VAT or GST is often recoverable by businesses that are registered for it. If you can reclaim it, it is not a cost to you, though it still affects your cash flow. Ask your accountant.

## Worked example

These figures are **illustrative**. They match the calculator's default values. Replace them with your own.

| Item | Amount |
| --- | --- |
| Quantity | 1,000 units |
| Supplier price | 2.50 per unit, so goods value 2,500.00 |
| International freight | 600.00 |
| Insurance at 0.5% of goods | 12.50 |
| Customs value | 2,500.00 + 600.00 + 12.50 = 3,112.50 |
| Customs duty at 5% | 155.63 |
| Import tax at 20% on (3,112.50 + 155.63) | 653.63 (not included if you can reclaim it) |
| Port, broker and handling | 250.00 |
| Inland delivery and other | 150.00 |
| **Total with import tax included** | **4,321.75** |
| **Landed cost per unit** | **4.32** |
| **Total with import tax reclaimed** | **3,668.13, or 3.67 per unit** |

A supplier price of 2.50 became a landed cost of 3.67 to 4.32 per unit. Pricing the product from the 2.50 alone would have wiped out your margin.

## Costs people often forget

- **Port and terminal charges,** and charges for unloading at the destination
- **Customs broker or forwarder fees,** and documentation fees
- **Inland transport** from the port to your warehouse
- **Inspection and testing costs.** See our guide on [pre-shipment inspection]({{ '/2026/12/04/pre-shipment-inspection-india-how-to-check-goods-before-shipping/' | relative_url }}).
- **Bank and payment charges,** and exchange-rate movement
- **Packaging, labelling and re-work** to meet your market's requirements
- **Storage and demurrage** if goods wait at the port
- **Samples and sample freight,** which you paid before the order
- **Returns and damage allowances**

## How to use landed cost

1. **Compare suppliers** on landed cost, not unit price. A cheaper quote with expensive freight can lose.
2. **Compare Incoterms.** A quote on EXW needs more costs added than one on FOB or CIF. See our guide on [Incoterms explained]({{ '/2026/11/25/incoterms-explained-importing-from-india-exw-fob-cif-ddp/' | relative_url }}).
3. **Set your selling price** from the landed cost, plus your overhead and margin.
4. **Build a buffer** for exchange-rate and freight changes.
5. **Recalculate** whenever freight rates, duty rates or quantities change.
6. **Use the same method for every product,** so that your numbers can be compared.

For the full import process, see our guides on [importing from India to the UK]({{ '/2026/12/27/importing-from-india-to-the-uk-step-by-step-guide-ceta/' | relative_url }}) and [importing from India to the US]({{ '/2026/11/19/importing-from-india-to-the-us-step-by-step-guide/' | relative_url }}). For negotiating the supplier price and terms, read our guide on [negotiating with Indian suppliers]({{ '/2026/12/30/negotiate-with-indian-suppliers-moq-samples-pricing-lead-times/' | relative_url }}).

## Landed cost checklist

- ✅ You have a written quote with the Incoterm and the named place
- ✅ Freight and insurance are quoted for the same terms
- ✅ You know the duty rate for your product's tariff code, from your own country's tariff
- ✅ You know the import tax rate, and whether you can reclaim it
- ✅ Port, broker and handling fees are quoted
- ✅ Inland delivery to your warehouse is included
- ✅ Inspection, testing and bank charges are included
- ✅ You added an allowance for exchange-rate and freight changes
- ✅ You calculated the landed cost per unit and compared it with your selling price
- ✅ A customs broker has confirmed the duty and tax assumptions

## Common mistakes

- **Pricing from the supplier's unit price.**
- **Forgetting that duty is calculated on the customs value,** which includes freight and insurance.
- **Treating reclaimable import tax as a cost,** or forgetting it when it is not reclaimable.
- **Using a rough duty rate** instead of looking up the right tariff code.
- **Leaving out inland delivery and handling.**
- **Not updating the calculation** when quantities or freight change.

## FAQ

**What is the difference between landed cost and the price I pay the supplier?**
The supplier price covers the goods under the agreed terms. Landed cost adds everything needed to get the goods to your door, including freight, duty, taxes and fees.

**Does the calculator work for any country?**
It uses a common structure, but customs valuation, duty and tax rules differ. Enter your own rates, and check the method with your customs broker.

**Is import VAT a cost?**
For a business that can reclaim it, it is not a cost, but it still affects cash flow. For a business that cannot reclaim it, it is part of the landed cost.

**How accurate is the result?**
It is an estimate. It is only as good as the numbers you enter. Replace estimates with real quotes as soon as you have them.

**Should I include currency conversion?**
Yes. Convert all figures into one currency, and add a buffer for rate changes.

{% include lead-form.html topic="trade" %}

*This calculator and guide are for general information and are not customs, tax or financial advice. Confirm duty, tax and valuation rules with your customs broker and accountant.*
