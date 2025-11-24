# homework-2
Мій 2 урок
// Якщо змінна більше нуля - виведіть true, менше - false
//Перевірте це на варіантах  1, 0, -3.
let a1 = 1;
        let a2 = 0;
        let a3 = -3;

        console.log(a1 > 0); 
        console.log(a2 > 0); 
        console.log(a3 > 0); 


// Якщо змінна ="test" - виведіть true,
//Перевірте це на варіантах  'test', "qwerty", true
 let b1 = "test";
        let b2 = "qwerty";
        let b3 = true;

        console.log(b1 === "test"); 
        console.log(b2 === "test"); 
        console.log(b3 === "test"); 


// Якщо змінна більше 10 -  відніміть 5,
//менше - додайте 5, результат виведіть в консоль
//Перевірте це на варіантах  1, 10, 13.
let num = +prompt("Введіть число не більше 10");

        if (num >= 10) {
            console.log(num - 5);
        } else {
            console.log(num + 5);
        }


//Зробіть сервіс який отримує число від 1 до 12
// виведіть місяць який дорівнює числу
let  mans = +prompt("Введіть число від 1 до 12");
        switch(mans){
            case 1:
                console.log("Січень");
                break;
            case 2:
                console.log("Лютий")
                break;
            case 3:
                console.log("Березень")
                break;
            case 4:
                console.log("Квітень");
                break;
            case 5:
                console.log("Травень")
                break;
            case 6:
                console.log("Червень")
                break;
            case 7:
                console.log("Липень");
                break;
            case 8:
                console.log("Серпень")
                break;
            case 9:
                console.log("Вересень")
                break;
            case 10:
                console.log("Жовтень");
                break;
            case 11:
                console.log("Листопад")
                break;
            case 12:
                console.log("Грудень")
                break;
            
        }


//Зробіть сервіс який отримує тризначне число
//Поверніть користувачу сумму цих чисел
let num = prompt("Введіть тризначне число");

        let sum =
            Number(num[0]) +
            Number(num[1]) +
            Number(num[2]);

        console.log("Сума цифр:", sum);

