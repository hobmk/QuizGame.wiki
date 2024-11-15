# Socket-Based Quiz Game

A simple quiz game built with Java socket programming. The server manages multiple clients, and clients can participate in a quiz with real-time feedback.

---

## What This Project Does
- A server handles multiple clients using a thread pool
- Clients receive quiz questions and submit answers
- Real-time feedback and scoring are provided

---

## How to Use
1. Start the server program
2. Launch one or more clients
3. Press Button 'Connect to Server'

<img width="403" alt="1 GUI 동작" src="https://github.com/user-attachments/assets/3b624592-2ce1-470f-96ab-124224428085">

3. Answer the quiz questions displayed on the client

<img width="795" alt="3 answer 입력" src="https://github.com/user-attachments/assets/8f109c18-1022-41e9-b224-11572f7633a4">


4. View the feedback for each answer

<img width="114" alt="Feedback" src="https://github.com/user-attachments/assets/d3876cdf-86f5-4c5c-96e5-38fd4fd020c3">

5. View the final score after completing the quiz

<img width="795" alt="4 final score" src="https://github.com/user-attachments/assets/45bff6cb-47ce-4e72-9b22-c905eb693af4">

---

## Key Components
- **Socket_Server**: Manages the server and client connections
- **ClientHandler**: Processes each client in a separate thread
- **Socket_Client**: Connects to the server and handles communication
- **Socket_Client_GUI**: Provides a graphical interface for users

---

## Example Flow
1. The client press connect button
2. The server sends a quiz question
3. The client submits an answer
4. The server validates the answer and sends feedback
5. The final score is sent after the quiz ends

---

## Notes
- Ensure the server is started before launching the clients
- The GUI version makes it easier to participate in the quiz
- Questions can be customized by modifying the code

