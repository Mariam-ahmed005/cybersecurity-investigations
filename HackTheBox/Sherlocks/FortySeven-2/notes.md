# FortySeven-2 – Investigation Notes

## Task 1 – Identifying the Original Filename

**Objective:** Identify the original filename of the executable.

### Investigation Process

1. Examined the provided Base64-encoded string.
2. Attempted to decode it using:

   ```bash
   echo -n "File name" | base64 -d
   ```

3. The output contained non-readable characters, so I inspected the decoded bytes using `xxd`:

   ```bash
   echo -n "File name" | base64 -d | xxd
   ```

4. Used `strings` to extract readable character sequences:

   ```bash
   echo -n "File name" | base64 -d | strings
   ```

5. Since decoding did not directly reveal the original filename, I moved on to examining the executable itself and its metadata:

    ``` bash
    exiftool "File name"
    ```

### Finding

The original filename of the executable was:

`04122023.exe`

### Key Takeaway

Base64 decoding does not necessarily produce readable text. When investigating Windows executables, examining PE metadata can provide useful information, including the original filename.