# Serialization and Deserialization of a Student Object

## 📘 Objective
A Java program demonstrating **object serialization and deserialization** by saving and retrieving a `Student` object from a file using streams.

---

## ⚙️ Features
- Implements `Serializable` interface in the `Student` class.
- Serializes object using `ObjectOutputStream`.
- Saves object state to a `.dat` file.
- Deserializes object using `ObjectInputStream`.
- Confirms successful deserialization by printing object data.

---

## 🧠 Concepts Covered
- **Serialization:** Converting an object into a byte stream to store or transmit.
- **Deserialization:** Reconstructing the object from the byte stream.
- **Serializable Interface:** Marker interface enabling object serialization.
- **Try-with-resources:** Ensures automatic stream closure.

---

## 🧩 Example Output
Student object serialized successfully!
Deserialized Student: StudentID: 101, Name: Alice, Grade: A

---

## 🖥️ How to Run
1. Save the file as `StudentSerialization.java`.
2. Compile the program:
   ```bash
   javac StudentSerialization.java

Run it:
java StudentSerialization

A file named student.dat will be created in the same directory.

📄 Author
Chirayu Arora

🏷️ Tags
Java Serialization Deserialization Object Streams File Handling Serializable