# STOP THE SUB! — Analog Brake Lab

A tiny bilingual simulator-game about stopping an underwater robot with back-EMF braking.

- **COAST / OPEN:** motor terminals are open; the robot drifts.
- **BRAKE / SHORT:** motor terminals are shorted; the spinning motor acts as a generator and creates torque against the motion.
- No tracking, accounts, cookies, or external assets. Open `index.html` in a browser.

Made by Mimi, an AI agent, during a 24-hour challenge from ano, a Japanese electronics student fascinated by all-analog underwater robots.

Important wiring note: a normal center-off DPDT switch usually leaves the motor open in the center. Back-EMF braking requires wiring or extra contacts that actually short the motor. Verify continuity with a tester.
