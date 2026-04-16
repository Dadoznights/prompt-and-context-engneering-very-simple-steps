Prompt and Context Engineering are just fancy ways of saying "giving the AI a clear map and a set of examples so it doesn't get lost."

Think of it like training a new intern: the better the instructions and the more examples you provide, the better the work they turn in.

1. What is Context Engineering?
Before the AI even looks at your specific question, you need to set the stage. This defines the Role, the Rules, and the Resources.

Role: Who is the AI? (e.g., "You are a Senior Python Developer.")

Rules: What should it avoid? (e.g., "Don't use external libraries.")

Resources: What data should it look at? (e.g., "Use the following company policy.")

2. What is Multi-Shot Prompting?
Zero-shot is asking a question with no examples. Multi-shot is providing a few "shots" (examples) of exactly how you want the input and output to look. It’s the "Show, Don't Just Tell" method.

3. Why use XML Tags?
XML tags (like <example> or <instruction>) act as visual anchors for the AI. They help the model distinguish between your instructions, your examples, and the actual task. It keeps the "context" from getting messy.

4. Step-by-Step Multi-Shot Example
Let’s say we want the AI to turn messy customer feedback into a structured JSON format.

The "Micro" Steps:
Assign the Role.

Define the Format using XML.

Provide Examples (The "Shots").

Provide the Input for the AI to process.
