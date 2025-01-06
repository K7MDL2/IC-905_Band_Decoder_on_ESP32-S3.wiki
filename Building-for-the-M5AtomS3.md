## If you want to compile and run his on the M5AtomsS3 these are the steps required

### Enable AtomS3 in the code

Uncomment $define ATOMS3 located in the main file.   This will activate appropriate M5 library and display code.

![{4E0A9EE1-C7FF-4F2E-B9B6-036C485145F2}](https://github.com/user-attachments/assets/bf0bd230-8fd7-46e4-9651-89a896cc1eb5)

becomes this

![{AEEBEB7F-CE8B-4CF0-8220-B7B4AEAEA9C1}](https://github.com/user-attachments/assets/e4f368aa-72fb-4600-86f6-c401600dbddc)


### Set your com port 

Hold the AtomS3 reset button for 3-4 seconds.  Watching device manager Serial ports list, you should see your CPU show up.  Here it appears as COM14

![{E87E6233-ED9F-42B1-AA3E-B14153509ACE}](https://github.com/user-attachments/assets/32450b06-ae61-4567-8a4e-192529e521c7)

Select the comm port control in the tool bar

![{996CB350-00AB-4AB5-8B37-40C1C04B1021}](https://github.com/user-attachments/assets/48a19fa3-a315-4784-a893-b2e4a0e6f53c)

You will see USB serial port devices listed.  The ESP32 devices will have extra information.  Select the COM14 device.

![{16DD53E3-529A-44B0-AB6A-F3673ABEC009}](https://github.com/user-attachments/assets/bbb1e82a-86f7-411e-8946-2b4d069ab223)

Success

![{6A51EF00-81A7-4EC4-A460-DF5DC34610B6}](https://github.com/user-attachments/assets/0336dadb-e582-49ae-ae1b-50fa3d041430)



### UART Flash Method

Select UART flash method icon in the tool bar

![{13D993C4-33EE-4BEC-9F1F-4CD7CE406CEF}](https://github.com/user-attachments/assets/cdf2f4cc-f63d-4556-bc1d-84d320d9e6f0)

3 options will appear, choose UART

![{B3767933-2E92-4DD4-B3A1-2D85B43346EF}](https://github.com/user-attachments/assets/22c3c961-b363-4ea0-8f78-859e484c03f8)

Success

![{D24EDB31-EA1E-4F47-A214-6D2117791BA8}](https://github.com/user-attachments/assets/496cbbc0-1dee-4d7c-a3d2-1de978bd32d8)



### Set your CPU model to ESP32S3

Select the esp32s3 target in the tool bar.

![{13FA16A9-A1BF-48C1-BC57-483516A23A2B}](https://github.com/user-attachments/assets/5a53e3a9-0dfa-4929-a4a0-3426d4670037)

Select esp32s3 from the list

![{C6D89330-0FF4-40FB-8C27-A31C1A7B0D66}](https://github.com/user-attachments/assets/d86bb2b9-c4fa-4665-9c67-ef316e9e6f54)

You will get a list of 3 model options:  Pick the first, (via built-in debug via JTAG ...)

![{D6B6ACD2-AA14-4569-9CB0-5F20152A359A}](https://github.com/user-attachments/assets/accb6338-11e1-49dd-bb31-28ec211618ee)


The IDE should run some update notifications successfully.   It is not unusual for setting the target to fail though.

![{D3703C40-8CA3-42C3-9C86-7D09C30BFD45}](https://github.com/user-attachments/assets/bcfb6bd0-607c-4538-8479-45a1fbe2f050)

or this one

![{C38E5207-FD2F-44F3-8876-D2587ED11FC4}](https://github.com/user-attachments/assets/ac0c8b34-8618-4d80-a843-23310998217c)

Here is a sample error.  The notification is generic.  Examine the Terminal text for details.  Here the problem is the CMake does not like a directory I added "include" in the CMakeLists.txt file.

![{651CA2EB-78DD-485D-9B73-71AD756CF477}](https://github.com/user-attachments/assets/9c97fa2d-c66f-46d2-812f-b84c1def6a89)

![{B711424E-A973-456D-B799-F245AB50AE83}](https://github.com/user-attachments/assets/6b3c96cf-b54e-4bd9-a9cf-1f4e5b3bdd9a)

I removed "include" at the end of line 3

![{26ECEB31-56A4-4CCD-AB38-FD0A88DA4B20}](https://github.com/user-attachments/assets/12964a48-e93d-499b-87e5-b5488e32b4f4)

Cntl-E and press D to build and flash.  Or click on the wrench icon in the toolbar to just compile.    

![{06F62A67-21AE-409C-B397-F355F7E182E6}](https://github.com/user-attachments/assets/0df084d6-1559-4ad3-b6db-c5999ee8d4b7)


Hopefully no more errors if you are lucky.  I seem to get a lot of them, especially after starting up the Visual Studio editor and opening the project folder.

One of the remedies that can help at times is to re-run Configure Extension.  Some time it makes things worse. but usually not.

![{1C10BD44-B80D-4CC1-AE46-2C1F2DD3256D}](https://github.com/user-attachments/assets/eca110d5-c4c3-448e-9204-6498f22edf55)

![{8746E3E9-4BA1-4BB7-9DAE-E50F438012AC}](https://github.com/user-attachments/assets/5ae2d481-0e94-4e0a-99a1-857b8afa13f6)

![{9E47A590-A53A-4A6A-9536-DA77ED479313}](https://github.com/user-attachments/assets/c5f48f75-ecf7-4407-89eb-9b31dde02508)

![{018E4013-898B-4D0E-9FD4-83A1F9BAF272}](https://github.com/user-attachments/assets/9613d39d-74c8-4721-907c-bea2b324ed34)

I always choose the same button hoping to avoid messing things up.  Here I choose the middle option with idf-git\2.39.2  because that seems to work and choosing something else breaks things.

![{545A4DEC-9181-44E3-8C45-EAB9AB2EB515}](https://github.com/user-attachments/assets/d2272717-cbdd-4c9b-bda4-d3332fae3846)

Choose set device target

![{AC36F9B9-9101-4CC3-B30D-A8C59C18021E}](https://github.com/user-attachments/assets/de3793b9-4585-48b7-8146-219a4ce75efb)


Maybe it will work. If not, I then delete the build folder.

![{32BDE59C-1565-479D-B5F0-4243AE5E68EC}](https://github.com/user-attachments/assets/fdec7384-4ae4-48dd-8003-1e12536b0faf)


Sometimes I exit VS Code and start again.  I often see a notification pop up in the lower right corner asking if you want to Generate json.  This often fixes things.  Setting the esp32s3 usually works and compiles work again.

When it compiles you will see a lot of warnings.  These can be ignored.  Most all are deprecated graphics library arguments for color.  Will figure out how to fix them someday.







