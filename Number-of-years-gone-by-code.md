When you view an "On This Day" page you will see that it shows how many years have gone by since the event it is about took place the following code is used to generate the number of years gone by.

First place the following where you want the number to be displayed on the page
`<span id="age1"></span>`

Then at the bottom of the page add the following script:

`<script>
var dob = 'yyyymmdd';
var year = Number(dob.substr(0, 4));
var month = Number(dob.substr(4, 2)) - 1;
var day = Number(dob.substr(6, 2));
var today = new Date();
var age1 = today.getFullYear() - year;
if (today.getMonth() < month || (today.getMonth() == month && today.getDate() < day)) {
  age1--;
}
document.getElementById("age1").innerHTML=age1;
</script>`

Replace "yyyy" with the year, "mm" with the month and "dd" with the day all as numerical values.

When the webpage is viewed `<span id="age1"></span>` will be replaced with a number if you view the HTML for one of my "On This Day" you will see I use the following line to make clear what the number is for "`<span id="age1"></span> years ago`"

**Note:** the reason I used age1 as the variable is so if I need to generate more than 1 number of years ago I can use the same code again and again as needed on a single page just by replacing age1 with age2, age3 and so on as needed.

This code is no longer being used on my Gitpages but is left here for reference.