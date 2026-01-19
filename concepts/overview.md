Core Security Concepts Practiced

This section outlines the main concepts practiced while completing the Bandit wargame.

1. Security Through Obscurity
   - Understanding that hidden files (starting with '.') are not secure.
   - Learning that simple encoding (Base64, ROT13) is not encryption.

2. Principle of Least Privilege
   - Why private keys require strict permissions (chmod 600).
   - Searching for files based on specific user and group ownership.

3. Data Sanitization & Input Handling
   - How spaces and special characters in filenames can break commands.
   - The importance of properly quoting or escaping input.

4. Network Service Interaction
   - The client-server model using netcat and OpenSSL.
   - Difference between cleartext (port 30000) and encrypted (port 30001) services.

5. Forensic Analysis Basics
   - Using the `file` command to determine a file's true type.
   - Following a data trail through multiple compression layers.

Key Takeaway:
The game emphasizes that understanding system fundamentals is more critical than knowing individual commands.

