# security.jcady.org: architecture

How this static site works: its pages, and where each form and link sends people.

Generated from docs/uml/diagrams.py and docs/uml/notes-vciso.md in the familysecurityplaybook repository by docs/uml/make.py. Edit the source there, then regenerate.

## Operations

Checked against the code on December 25, 2026, at commit `c7fdc4a`. Anything the code can't show says "not checked".

### What it is for

The public site of Jeff Cady Security: services, help after a scam, cyber insurance readiness, and five free tools.

### Where it runs

`https://security.jcady.org`, published by GitHub Pages from the `main` branch (the address is in `CNAME`). It is plain HTML, CSS and a little JavaScript. There is no server code.

### Repository and privacy

This repository is public, like the site. Nothing private belongs in it.

### Data stored

This site stores nothing. What a visitor sends through a contact form goes from their browser to HubSpot or Formspree and is kept there. The free tools run in the visitor's browser and send results only if the visitor chooses to. How long the form services keep a message was not checked.

### Sign-in and access

None. Every page is open to everyone.

### How it deploys

Merging to `main` publishes the files as they are. There is no build step and no automated test; `REVIEW-CHECKLIST.md` lists what to check by hand first.

### Scheduled work

None.

### Outside services

- **HubSpot forms** on the home and cyber insurance pages, with a **Formspree** form shown instead if HubSpot hasn't loaded after 4 seconds. The page for older adults uses Formspree.
- **Stripe** Payment Links for the services with a set price.
- **www.mansiosec.com** serves the five free tools, shown in a frame, and the small script that sizes the frame.
- **www.jcady.org** serves the shared style sheet for the home page, the cyber insurance page and the page for older adults, and a small shared script for the first two.
- **GoatCounter** counts page views. **Google Fonts** serves the fonts.

### Secrets

None. The form and payment addresses in the pages are public by design.

### Limits and costs

None set in the code.

### Restore and roll back

Everything is in this repository. To undo a change, revert its pull request and merge the revert; GitHub Pages publishes the earlier files. A new home would need the `CNAME` address pointed at it. Messages already sent live only in the form services.

### Known gaps

- Three pages depend on `www.jcady.org` for their look. The copies of `theme.css` and `theme.js` in this repository are not used by any page.
- The free tools depend on `www.mansiosec.com`. If it is down, those five pages show an empty frame.

## security.jcady.org

### The site and what it connects to

*Activity / component diagram.* A static site with no sign-in and no server of its own. What a visitor chooses to send goes straight from their browser to the service named.

```mermaid
flowchart LR
  V["Visitor"] --> SITE["security.jcady.org<br/>static pages on GitHub Pages"]
  SITE -- "contact forms" --> FORMS["HubSpot form,<br/>or Formspree"]
  SITE -- "Pay buttons" --> ST["Stripe checkout"]
  SITE -- "free tools shown in a frame" --> MS["www.mansiosec.com"]
  SITE -. links .-> FSP["familysecurityplaybook.com and its<br/>business site"]
  SITE -. "page counts" .-> GC["GoatCounter"]
  SITE -. "shared colors and styles" .-> JC["www.jcady.org"]
  SITE -. fonts .-> GF["Google Fonts"]
  FORMS --> JEFF["Jeff"]
```

### Pages and where each one leads

*Activity / component diagram.* Nine pages and one old address that forwards. The five tool pages (readiness, insurance check, incident timeline, office checkup, office drill) are thin wrappers: each shows a tool from www.mansiosec.com in Jeff Cady Security's name.

```mermaid
flowchart LR
  V["Visitor"] --> IDX["index.html<br/>vCISO, consulting, incident response"]
  IDX --> ER["er.html<br/>help for older adults after a scam"]
  IDX --> INS["insurance.html<br/>cyber insurance readiness"]
  IDX --> TOOLS["tools.html<br/>free security tools"]
  IDX --> RC
  IDX --> TL
  INS --> TOOLS
  TOOLS --> RC["rc.html<br/>Security Readiness Check"]
  TOOLS --> IC["insurance-check.html<br/>cyber insurance quick check"]
  TOOLS --> TL["incident-timeline.html<br/>Incident Timeline"]
  TOOLS --> OC["office-checkup.html<br/>Small Office Security Checkup"]
  TOOLS --> OD["office-drill.html<br/>office scam drill"]
  RC & IC & TL & OC & OD -- "frame, sized by embed.js" --> MS["www.mansiosec.com<br/>the tool itself"]
  MS -. "only if the visitor chooses to send results" .-> MAILJ["Jeff"]
  IDX & INS -- "contact form" --> HS["HubSpot form"]
  HS -. "if it hasn't loaded after 4 seconds" .-> FS["Formspree"]
  ER -- "call-back form" --> FS
  HS --> MAILJ
  FS --> MAILJ
  ER & INS -- "Stripe payment links" --> ST["Stripe checkout"]
  IDX -. link .-> BCK["business.familysecurityplaybook.com/checkup"]
  ER -. "first-hour steps" .-> HN["familysecurityplaybook.com/help-now/"]
  ER & IDX -. "Write down what happened" .-> RECS["familysecurityplaybook.com/help-now/record.html"]
  OLD["family-security-playbook-demo.html<br/>old address"] -. "forwards" .-> FSP["familysecurityplaybook.com"]
```
