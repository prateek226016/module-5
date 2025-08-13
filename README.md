# module-5
# assignment 4
# task 1

try:
    file=open("sample.txt","r")
    print(file.read())
    file.close()
except FileNotFoundError:
    print("The file 'sample.txt' was not found")

  # task2

content=input("Enter the content: ")
file=open("output.txt","w")
file.write(content)
print("Data successfully written to 'output.txt'")
file.close()

append=input("Enter the content: ")
file=open("output.txt","a")
file.write("\n"+ append)
print("Data successfully appended" )
file.close()

file=open("output.txt","r")
print(file.read())
file.close()
    
