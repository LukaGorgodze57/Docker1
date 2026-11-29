# Docker1 
# Docker-ის საფუძვლები

## პროექტის აღწერა

დავალების მიზანია Docker კონტეინერების, იმიჯებისა და Volume-ების გამოყენების შესწავლა. დავალება შედგება სამი ნაწილისგან.

## ნაწილი 1 — Docker კონტეინერები

### ნაბიჯი 1 — Hello World კონტეინერის გაშვება

*ბრძანება:*
docker run hello-world

*აღწერა:* გავუშვი Hello World კონტეინერი Docker-ის მუშაობის შესამოწმებლად.

### ნაბიჯი 2 — Ubuntu კონტეინერის გაშვება

*ბრძანება:*
docker run -it ubuntu bash

*აღწერა:* გავუშვი Ubuntu კონტეინერი ინტერაქტიულ რეჟიმში.

### ნაბიჯი 3 — curl-ის ინსტალაცია და ინტერნეტის შემოწმება

*ბრძანებები:*
apt update
apt install -y curl
curl -I https://www.google.com

*აღწერა:* განვაახლე პაკეტების სია, დავაყენე curl და შევამოწმე ინტერნეტთან კავშირი.

### ნაბიჯი 4 — კონტეინერიდან გამოსვლა

*ბრძანება:*
exit

*აღწერა:* გამოვედი Ubuntu კონტეინერიდან.

### ნაბიჯი 5 — კონტეინერების მართვა

*ბრძანებები:*
docker ps -a
docker stop CONTAINER_ID
docker rm CONTAINER_ID

*აღწერა:* გამოვიტანე ყველა კონტეინერის სია. გავაჩერე და წავშალე არჩეული კონტეინერი.

## ნაწილი 2 — Python აპლიკაციის Docker იმიჯის შექმნა

### ნაბიჯი 1 — პროექტის საქაღალდის შექმნა

*ბრძანებები (VS Code Terminal / PowerShell):*
cd ([Environment]::GetFolderPath("Desktop"))
mkdir docker-python-app
cd docker-python-app
code .

*აღწერა:* VS Code-ის ტერმინალის გამოყენებით შევქმენი სამუშაო საქაღალდე და გავხსენი პროექტი.

### ნაბიჯი 2 — Python სკრიპტის შექმნა

შევქმენი app.py ფაილი.

*კოდი:*
print("Hello from my Python Docker container!")
print("My first Docker application is running!")

*აღწერა:* შევქმენი მარტივი Python პროგრამა, რომელიც კონსოლში ორ შეტყობინებას ბეჭდავს.

### ნაბიჯი 3 — Dockerfile-ის შექმნა

*კოდი:*
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]

*აღწერა:* შევქმენი Dockerfile, რომელიც განსაზღვრავს Python აპლიკაციის Docker იმიჯის აგებას და გაშვებას.

### ნაბიჯი 4 — Docker იმიჯის აწყობა

*ბრძანება:*
docker build -t my-python-app .

*აღწერა:* Dockerfile-ის გამოყენებით ავაწყვე საკუთარი Python აპლიკაციის იმიჯი.

### ნაბიჯი 5 — კონტეინერის გაშვება

*ბრძანება:*
docker run --rm my-python-app

*აღწერა:* გავუშვი შექმნილი Docker იმიჯი და მივიღე Python პროგრამის შედეგი.

*მოსალოდნელი შედეგი:*
text
Hello from my Python Docker container!
My first Docker application is running!

### ნაბიჯი 6 — იმიჯისთვის თეგის მინიჭება

*ბრძანებები:*
docker tag my-python-app my-python-app:v1
docker images

*აღწერა:* იმიჯს მივანიჭე დამატებითი v1 თეგი და გამოვიტანე არსებული იმიჯების სია.

## ნაწილი 3 — Docker Volumes

### ნაბიჯი 1 — Named Volume-ის შექმნა

*ბრძანებები:*
docker volume create my-data-volume
docker volume ls

*აღწერა:* შევქმენი სახელდებული Docker Volume და შევამოწმე მისი არსებობა.

### ნაბიჯი 2 — კონტეინერის გაშვება Volume-ით

*ბრძანება:*
docker run -it --name volume-container1 -v my-data-volume:/data ubuntu bash

*აღწერა:* გავუშვი Ubuntu კონტეინერი და მივაბი მას შექმნილი Volume.

### ნაბიჯი 3 — ფაილის შექმნა და შენახვა

*ბრძანებები:*
echo "This file is saved in Docker Volume" > /data/test.txt
cat /data/test.txt

*აღწერა:* Volume-ში შევქმენი ტექსტური ფაილი და შევამოწმე მისი შიგთავსი.

### ნაბიჯი 4 — პირველი კონტეინერის წაშლა

*ბრძანებები:*
exit
docker rm volume-container1

*აღწერა:* გამოვედი პირველი კონტეინერიდან და წავშალე იგი.

### ნაბიჯი 5 — მონაცემების შენარჩუნების შემოწმება

*ბრძანებები:*
docker run -it --name volume-container2 -v my-data-volume:/data ubuntu bash
cat /data/test.txt

*აღწერა:* გავუშვი მეორე კონტეინერი იმავე Volume-ით და დავადასტურე, რომ პირველი კონტეინერის წაშლის შემდეგ ფაილი შენარჩუნებული იყო.

*მოსალოდნელი შედეგი:*
text
This file is saved in Docker Volume

## დასკვნა

დავალების ფარგლებში გავეცანი Docker-ის ძირითად ფუნქციებს. გავუშვი და ვმართე კონტეინერები, შევქმენი Python აპლიკაციის Docker იმიჯი და გამოვიყენე Docker Volume მონაცემების მუდმივად შესანახად.
