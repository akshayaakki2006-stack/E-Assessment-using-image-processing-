# E-Assessment-using-image-processing-
The project is about correcting the omr sheet using the machines 
# code 
from tkinter import *
from tkinter import messagebox, simpledialog, filedialog, Toplevel
import cv2
import imutils
from imutils.perspective import four_point_transform
from imutils import contours
import numpy as np
import matplotlib.pyplot as plt

ANSWER_KEY = {0: 1, 1: 4, 2: 0, 3: 3, 4: 1}
paper = None
newwin = None
username_verify = StringVar()
password_verify = StringVar()
username_login_entry = None
password_login_entry = None

def uploadPaper():
    global paper, newwin
    sname = simpledialog.askstring("Enter Student Name", "Enter Student Name", parent=newwin)
    if not sname:
        return
    paper = filedialog.askopenfilename(initialdir="images", title="Select Answer Sheet",
                                       filetypes=(("Image Files", "*.jpg *.png *.jpeg"),))
    if not paper:
        return
    image = cv2.imread(paper)
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    blurred = cv2.GaussianBlur(gray, (5, 5), 0)
    edged = cv2.Canny(blurred, 75, 200)
    cnts = cv2.findContours(edged.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    cnts = imutils.grab_contours(cnts)
    docCnt = None
    if len(cnts) > 0:
        cnts = sorted(cnts, key=cv2.contourArea, reverse=True)
        for c in cnts:
            peri = cv2.arcLength(c, True)
            approx = cv2.approxPolyDP(c, 0.02 * peri, True)
            if len(approx) == 4:
                docCnt = approx
                break
    if docCnt is None:
        messagebox.showerror("Error", "Could not find the answer sheet edges.")
        return
    paper = four_point_transform(image, docCnt.reshape(4, 2))
    warped = four_point_transform(gray, docCnt.reshape(4, 2))
    thresh = cv2.threshold(warped, 0, 255, cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
    cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    cnts = imutils.grab_contours(cnts)
    questionCnts = []
    for c in cnts:
        (x, y, w, h) = cv2.boundingRect(c)
        ar = w / float(h)
        if w >= 20 and h >= 20 and 0.9 <= ar <= 1.1:
            questionCnts.append(c)
    questionCnts = contours.sort_contours(questionCnts, method="top-to-bottom")[0]
    correct = 0
    for (q, i) in enumerate(np.arange(0, len(questionCnts), 5)):
        cnts = contours.sort_contours(questionCnts[i:i + 5])[0]
        bubbled = None
        for (j, c) in enumerate(cnts):
            mask = np.zeros(thresh.shape, dtype="uint8")
            cv2.drawContours(mask, [c], -1, 255, -1)
            mask = cv2.bitwise_and(thresh, thresh, mask=mask)
            total = cv2.countNonZero(mask)
            if bubbled is None or total > bubbled[0]:
                bubbled = (total, j)
        k = ANSWER_KEY.get(q, -1)
        color = (0, 255, 0) if k == bubbled[1] else (0, 0, 255)
        if k == bubbled[1]:
            correct += 1
        cv2.drawContours(paper, [cnts[bubbled[1]]], -1, color, 3)
    score = (correct / 5.0) * 100
    with open("marks.txt", "a+") as f:
        f.write(sname + "," + str(score) + "\n")
    cv2.putText(paper, "{:.2f}%".format(score), (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 0, 255), 2)
    cv2.imshow("Exam Sheet", paper)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
    messagebox.showinfo("Score", f"{sname}'s Score: {score:.2f}%")

def marksGraph():
    names, marks, explode = [], [], []
    try:
        with open("marks.txt", "r") as file:
            for line in file:
                line = line.strip()
                if not line:
                    continue
                arr = line.split(",")
                names.append(arr[0])
                marks.append(float(arr[1]))
                explode.append(0)
    except FileNotFoundError:
        messagebox.showerror("Error", "No marks found.")
        return
    if names:
        explode[0] = 0.1
        fig1, ax1 = plt.subplots()
        fig1.suptitle('Marks Graph', fontsize=20)
        ax1.pie(marks, explode=explode, labels=names, autopct='%1.1f%%', shadow=True, startangle=90)
        ax1.axis('equal')
        plt.show()

def loadPaper():
    global main, newwin
    newwin = Toplevel(main)
    newwin.geometry("600x400")
    main.withdraw()
    font1 = ('times', 14, 'bold')
    Button(newwin, text="Upload MCQ Paper", command=uploadPaper, font=font1).place(x=200, y=50)
    Button(newwin, text="View Marks Graph", command=marksGraph, font=font1).place(x=200, y=100)

def viewmarks():
    sname = simpledialog.askstring("Enter Your Name", "Enter Your Name", parent=main)
    found = False
    try:
        with open("marks.txt", "r") as file:
            for line in file:
                arr = line.strip().split(",")
                if arr[0] == sname:
                    messagebox.showinfo("Your Marks", f"{sname}'s Marks: {arr[1]}")
                    found = True
                    break
        if not found:
            messagebox.showinfo("Error", "Name not found in records.")
    except FileNotFoundError:
        messagebox.showerror("Error", "No marks found.")

def login():
    global username_login_entry, password_login_entry
    username = username_verify.get()
    password = password_verify.get()
    username_login_entry.delete(0, END)
    password_login_entry.delete(0, END)
    if username == "faculty" and password == "faculty":
        loadPaper()
    else:
        messagebox.showerror("Invalid Login", "Invalid Login Details")

main = Tk()
main.title("Faculty Login Screen")
main.geometry("800x600")
main.config(bg='skyblue')
Label(main, text='E-ASSESSMENT USING IMAGE PROCESSING', bg='brown', fg='white',
      font=('times', 20, 'bold'), height=3, width=50).place(x=5, y=5)
font1 = ('times', 14, 'bold')
Label(main, text="Username * ", bg='skyblue', font=font1).place(x=200, y=150)
Label(main, text="Password * ", bg='skyblue', font=font1).place(x=200, y=200)
username_login_entry = Entry(main, textvariable=username_verify)
username_login_entry.place(x=320, y=150)
password_login_entry = Entry(main, textvariable=password_verify, show='*')
password_login_entry.place(x=320, y=200)
Button(main, text="Login", command=login, font=font1).place(x=250, y=250)
Button(main, text="Student View Marks", command=viewmarks, font=font1).place(x=350, y=250)
main.mainloop()
 # Explanation 
 E-Assessment Using Image Processing is an innovative system that can automate the assessment of exams to enhance efficiency, accuracy, and security. Conventional assessment processes are time-consuming, inaccurate, and vulnerable to human errors. The proposed project incorporates AI and computer vision technology, which utilizes Optical Character Recognition (OCR) to read and recognize handwritten or printed responses as digital text and Optical Mark Recognition (OMR) to automatically assess multiple-choice questions. Machine learning algorithms can ensure accurate and unbiased assessment results, while real-time proctoring with facial recognition, eye tracking, and object detection can eliminate cheating. The system can alert invigilators when it detects any irregular behavior, such as the presence of more than one face or the use of unauthorized devices. The proposed system can automate assessment processes, produce performance reports and graphs, and offer a scalable, reliable, and transparent solution for contemporary educational institutions
 # Tools & Technologies Used

Python – Core programming language

Tkinter – Graphical User Interface (GUI)

OpenCV – Image processing and computer vision

NumPy – Numerical operations on image data

Imutils – Image transformation and contour handling

Matplotlib – Generating performance charts

Text File – Simple database to store student marks
