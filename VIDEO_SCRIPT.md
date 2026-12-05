# Video script (2:00)

Judges stop at 2:00. Narration is paced at about 2.5 words per second.

| Time | On screen | Narration |
|---|---|---|
| 0:00–0:15 | Sam's WhatsApp to Fiona, then the dispute notice DP-2026-0412 (£1,320.00 plus £20.00 fee) | Sam is a builder. His customer wants £1,320 back over a leaking shower he never touched. He's sent it to his accountant, Fiona: "can you sort". |
| 0:15–0:40 | Form trigger submitted; Run 1 output with real pack files only: 3 of 5, missing items listed, question to Sam | Run one uses the real pack files: two emails and two bank lines, plus the dispute notice. It finds the charge and the job emails, so three of five. No agreed scope, no messages. So it won't recommend fighting. It asks Sam for the signed agreement and his chats. |
| 0:40–1:15 | Run 2 with the agreement and chat added. Red flag on the 9 Nov line "ill take a look at the shower tmrw". Then the 10 Nov line, clauses 3 and 6. Sam's form answer: "no just looked with a torch" | Run two adds the agreement and the chat. Same workflow, no code change. It flags a risk in Sam's own message: "I'll take a look at the shower". Then it answers it: his next-day message says he hasn't touched it. Clause three excludes showers, and clause six says looking is a courtesy. One question to Sam. He just looked with a torch. |
| 1:15–1:35 | Fiona's approval page: recommendation, 5 of 5, each quote with its source file path | Fiona sees the recommendation: fight, five of five. Every quote shows its source file, and a code step drops any quote that isn't word for word in that file. No win probability. She approves. |
| 1:35–1:50 | n8n execution view, then the Data Table row with the decision | This is the real n8n run, start to finish, and Fiona's decision saved to a Data Table. |
| 1:50–2:00 | Slide 3: real vs mocked, next step | The card payment, agreement and chats are mocked. Next, a case where it says settle. |

## Slides

**Slide 1: The problem**
- Customer disputes £1,320 plus a £20 fee
- Complaint: a shower Sam never worked on
- Sam doesn't know what to send
- Fiona's firm already holds the evidence

**Slide 2: How it works**
- n8n form, fetch files, Claude checklist
- Code drops any quote not in its source
- Asks Sam when evidence is missing
- Fiona approves; decision saved

**Slide 3: Real vs mocked, next**
- Real: pack emails and bank lines
- Mocked: card dispute, agreement, chats
- Next: Bennett bathroom, where it says settle
- Then every client in Fiona's book
