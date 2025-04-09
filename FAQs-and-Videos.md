<details>
<summary>⁉️ General FAQ</summary>
<br>

<details>
<summary>How to raise an issue in Pramaan?</summary>
<br>
Thank you for reaching out!  
Please submit your issue using the "Request Support" button on the right side, under "Quick Help Guide."
This ensures we collect all necessary details about the flow.
</details>

</details>

---

<details>
<summary>🛍️ Retail FAQ</summary>
<br>

<details>
<summary>I am integrating IGM 2.0, but the <code>core_version</code> in the payload shows 1.2. What should I do?</summary>
<br>

This is completely expected.  
The `core_version` refers to the ONDC retail protocol core (currently 1.2), and is not tied to the IGM version (1.0 or 2.0).  

Even when you're using IGM 2.0, the payload will continue to use `core_version: 1.2` because it follows the standard transaction format.

🔗 [See discussion and explanation here](https://github.com/ONDC-Official/pramaan/discussions/233)

</details>

<!-- Add more retail-specific questions here -->

</details>

---

<details>
<summary>🚚 Logistics FAQ</summary>
<br>

<details>
<summary>[Sample Question Placeholder]</summary>
<br>
Add your logistics-specific FAQs here.
</details>

</details>

---

<details>
<summary>✈️ Travel FAQ</summary>
<br>

<details>
<summary>[Sample Question Placeholder]</summary>
<br>
Add your travel-specific FAQs here.
</details>

</details>

---

<details>
<summary>🛺 Mobility FAQ</summary>
<br>

<details>
  <summary>Q: What to do if on_search is not received from Pramaan?</summary>
<br>
  <p>A: Verify payloads, logs, network flow, BAP ID, Gateway URL, timestamp, version, city code, message.category, and retry the request.</p>
</details>

<details>
  <summary>Q: If the Update endpoint is not available in the Swagger documentation, how is the Journey Updation process managed in Ride Hailing?</summary>
<br>
  <p>A: Journey updates are handled through actual data available post-journey, and the seller sends updates via unsolicited on_update.</p>
</details>

<details>
  <summary>Q: How to handle merchant side cancellation?</summary>
<br>
  <p>A: Merchant-side cancellations are managed by invoking the cancellation API with a valid reason code from the seller.</p>
</details>

<details>
  <summary>Q: How to handle or perform a technical cancellation?</summary>
<br>
  <p>A: Technical cancellations are triggered automatically by the system in case of failures or "ttl" expiry, based on predefined conditions.</p>
</details>


</details>

---

<details>
<summary>💸 Financial Services FAQ</summary>
<br>
<details>
<summary>Q1: Why am I getting a "No Transaction Found" error on the UI?</summary>
<br>
A: Ensure that you start the process by initiating a search call and then hit the start button. If this sequence is not followed, Pramaan throws the "No Transaction Found" error on the UI.

</details>

<details>
<summary>Q2: Why is the loan principal returned as ₹4,00,000 even if I enter a lesser amount?</summary>
<br>
A: In the testing environment, the loan principal is hardcoded to ₹4,00,000. Regardless of the amount entered in the loan amount form, the principal will always be ₹4,00,000 as it is used for mocking the request.

</details>

<details>
<summary>Q3: I entered ₹20,000 as the prepay amount, but only one installment is being prepaid. Why is that?</summary>
<br>
A: The prepay amount is treated as applying to one deferred installment, regardless of the entered amount. This is because a mock value is used for prepayments in the testing environment. Enhancements are being worked on for improved accuracy.

</details>

<details>
<summary>Q4: In the seller app testing, the user details form opens first, but in the protocol, the search request is first. When will I receive the form data?</summary>
<br>
A: In the seller app flow, the user details form collects basic information first but is not posted immediately. A search call is initiated first, and once the gateway responds with on_search results from multiple lenders, the form data is posted to all lenders that responded.

</details>

<details>
<summary>Q5: I can only add the account aggregator ID of Finvu in Pramaan. How can I test with other AAs like Onemoney?</summary>
<br>
A: Pramaan supports Finvu as the only integrated AA for testing. Complete testing with Finvu, and then you can integrate with other AAs like Onemoney later, as the flows remain consistent, though integration steps may differ.

</details>

<details>
<summary>Q6: For IGM testing, why do I need to complete one transaction for the core flow?</summary>
<br>
A: One transaction must be completed for the core flow because Pramaan only initiates IGM once the order fulfillment is met successfully. Ensure the core flow is completed to proceed with IGM testing.

</details>

</details>
