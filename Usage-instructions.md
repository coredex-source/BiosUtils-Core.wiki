# Using GUI - Recommended:
- On Windows, download the exe from the releases tab or from the download link on the main page of the repository. (Python installation not required)
- On other OS, use the biosutils.py file after installing python.

# Using CLI - Recommended:
- On Windows, download the exe from the releases tab or from the download link on the main page of the repository. (Python installation not required)
- On other OS, use the biosutils.py file after installing python.
- ### For Windows -
      biosutils.exe -c2b -i input_file_path

- ### For any other OS - 
      biosutils.py -c2b -i input_file_path

### Note - Using the file from CLI without any arguments will just open the GUI format.
***

# Using imports - For developers:

# Caputils:
- ## Information:
  - caputils(capfile, output):
      - :param capfile: Path to the .cap file to process.
      - :param output: Path to the output file where the BIOS region will be saved.
- ## Usage:
  - import the core.py from the biosutilscore folder and use according to the above information.

