# DOM XSS in document.write sink using source location.search inside a select element

## 📌 Lab Description
This lab contains a DOM-based Cross-Site Scripting (XSS) vulnerability in the stock checker functionality.

- **Source:** `location.search`
- **Sink:** `document.write()`
- The input is rendered inside a `<select>` element.

---

## 🎯 Objective
Exploit the DOM XSS vulnerability to execute JavaScript (`alert(1)`).

---

## 🔍 Vulnerability Analysis

The application takes user input from the URL:


?productId=4&storeId=INPUT


This input is written into the DOM using:

```javascript
document.write(...)

Inside this HTML structure:

<select name="storeId">
  <option>USER_INPUT</option>
</select>
⚠️ Issue
Input is not sanitized ❌
Rendered inside <option> inside <select> ❌
JavaScript execution is restricted in this context
💡 Exploitation Strategy

To execute JavaScript:

Close <option>
Close <select>
Inject script
🚀 Payload Used
</option></select><script>alert(1)</script>
🌐 Final Exploit URL
?productId=4&storeId=</option></select><script>alert(1)</script>
💥 Result
Broke out of <option> and <select>
Injected executable JavaScript
Triggered alert(1)
Lab marked as solved ✅
🧠 Key Takeaways
Always identify context (HTML, attribute, JS)
Some elements (like <select>) restrict execution
Use context breaking to escape and inject payloads
🖼️ Screenshots
🔹 Before Exploitation

🔹 After Exploitation (Lab Solved)

🏁 Conclusion

This lab demonstrates how improper handling of user input in DOM sinks like document.write() can lead to XSS vulnerabilities, even in restricted HTML contexts.
