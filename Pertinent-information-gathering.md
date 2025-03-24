# Semi-Automatic Ball Launching Cricketing Machine  

## 1. Information Sources  

### *Primary Sources:*  
- *Market Survey:* Visited local sports stores to study commercial ball machines.  
- *Practical Testing:* Experimented with motor-driven wheels for launching.  
- *Prototyping:* Created small-scale models to test ball launching mechanisms.  

### *Secondary Sources:*  
- *Online Research:*  
  - Cricket ball launcher mechanisms from patents, research papers, and DIY projects.  
  - Product specifications from Amazon, Flipkart, Decathlon, and sports equipment brands.  

- *Technical References:*  
  - Motor selection guides from engineersgarage.com  
  - Ball trajectory physics from scientific research papers.  
  - Arduino-based speed control circuits from Adafruit, Instructables, and Arduino forums.  

---

## 2. Existing Solutions  

### *Market Research (Key Findings):*  
| Machine Type       | Features                                | Price Range (₹) |
|--------------------|----------------------------------------|----------------|
| *Basic Machines* | Manual spring-based launchers         | 5,000 – 15,000 |
| *Mid-Range*      | Motorized ball launchers, limited control | 20,000 – 50,000 |
| *Professional*   | High-end, programmable speed & spin   | 80,000+       |

### *Problems with Existing Machines:*  
 *Expensive:* Most machines cost ₹20,000+, making them inaccessible for local academies.  
 *Bulky Design:* Difficult to transport and requires large battery packs.  
 *Limited Adjustability:* Many models lack smooth speed and angle control.  


---

## 3. Components & Mechanisms  

### *Mechanical Components:*  
- *Dual-Wheel Launcher* – Spins the ball at controlled speeds.  
- *Geneva Wheel Feeder* – Ensures timed ball release.  
- *Lead Screw Mechanism* – Adjusts the launching angle (0° to 60°).  

### *Electronics & Control:*  
- *Arduino Uno* – Controls motor speed with PWM.  
- *24V DC Motors* – Powers the launching wheels.  
- *Li-ion Battery (12V/24V)* – Portable power source.  
- *Servo Motor* – Adjusts trajectory angle.  

---

## 4. Observations from Local Market & Online Stores  

| *Category*       | *Findings* |
|--------------------|-------------|
| *Sports Stores*  | Cricket ball weight: 156 g (leather ball). Machine should accommodate 4-8 balls. Soft rubber wheels needed for safety. |
| *Electronics*    | High-speed DC motors cost ₹1,500 – ₹3,500 each. 12V & 24V Li-ion batteries are widely available. |
| *Hardware*       | Aluminum preferred for lightweight frame. Bearings, rollers, and pulleys available. |

---




## 6. Circuit Diagram & Mechanism Design  

### *(A) Electrical Circuit Diagram*  
- *Arduino Uno* controls motor speed via PWM motor driver.  
- *24V DC Motors* launch the ball.  
- *Push Button/Remote Control* triggers ball launch.  
- *Servo Motor* adjusts angle for trajectory control.  

### *(B) Mechanical Design*  
- *Dual-Wheel Mechanism* – Two motors spin wheels to launch the ball.  
- *Geneva Wheel Feeder* – Rotates to release one ball per cycle.  
- *Lead Screw Angle Control* – Adjusts the launch angle (0° to 60°).  

---

## 7. References  

1. *Research Papers & Websites:*  
   - “Design of Automated Cricket Ball Launcher” – International Journal of Mechanical Engineering, 2023  
   - "DIY Ball Launcher Mechanism" – Instructables.com  
   - “Arduino PWM Speed Control for High Torque Motors” – EngineersGarage  

2. *Market & Pricing Data:*  
   - Flipkart & Amazon for component pricing.  
   - Decathlon & Sports Shops for cricket ball specifications.  

---

## 8. Conclusion  

The *Semi-Automatic Ball Launching Cricketing Machine* is a *low-cost, portable, and effective* alternative to expensive ball launchers.  

 *Custom Speed & Spin Control* – Dual-wheel motor mechanism with Arduino PWM control.  
 *Adjustable Angle* – Lead screw allows precise trajectory changes.  
 *Affordable Design* – much lower than market alternatives.  
 *Battery-Powered & Portable* – Ideal for both indoor and outdoor use.  

### *Next Steps:*  
1. *Prototyping & Testing* – Assemble the frame and test motor speed control.  
2. *Refinement* – Optimize ball feeding & improve trajectory precision.  
3. *User Interface* – Develop a remote-controlled or mobile app interface.  

 *Future Improvements:*  
- Automated shot detection  
- Programmable ball variations  

---

This report outlines a *realistic, feasible, and cost-effective* approach to designing a *semi-automatic cricket ball launcher* for improved training.  

---

