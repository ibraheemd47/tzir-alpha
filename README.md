# Tzir · Alpha presentation

The Alpha presentation of Tzir (ציר), the BGU Software Engineering final project for Moona Negev. All data in the screenshots is synthetic.

The first screen asks how you want to watch:

- **צופה (viewer):** follows the presenter's slide and any screenshot they open. Tapping "הבא" / "הקודם" browses freely, and "חזרה למציג" returns to the presenter's slide. The QR code (first and last slides, or press Q) opens https://ibraheemd47.github.io/tzir-alpha/?view, which skips the first screen.
- **מציג (presenter):** needs the presenter code. Every slide change and opened screenshot goes to the viewers through the public relay ntfy.sh: only the slide number, the step and the screenshot name. Messages are signed with a key that only the code unlocks, and viewers ignore anything unsigned, so nobody else can move their slides. A reload keeps the role for that browser tab.

Keys: → / Space / click: next · ←: back · N: speaker notes · F: full screen · Q: big QR code · Esc: close a screenshot.

A screenshot opens full size when clicked, and can be scrolled.
