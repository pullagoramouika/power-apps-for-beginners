# 10 · Components and diagnostics

**Power Apps · Expert** · [Course map](../README.md)

A component centralises reusable interface behaviour. Live monitor shows events and calls so performance decisions can be measured.

## Guided lab

1. Create a header component with a text input property Heading. Bind a label to the component’s Heading and reuse it twice.
2. Open Live monitor and run a consistent browse and refresh sequence.
3. Look for repeated list calls inside gallery labels. Replace redundant lookups with fields already on ThisItem.

## Check your work

Compare call counts before and after using the same data and sequence. If no duplicate calls exist, report that baseline instead of inventing a speedup.

## Interview practice

Why avoid lookups per row?

<details><summary>Compare your answer</summary>

A gallery can multiply remote requests. Fetch related information deliberately and measure network impact.

</details>

---

[Previous lesson](09-responsive-and-accessible-design.md) · [Next lesson](11-security-and-deployment.md)
