The script below checks for the current day and month and then jumps to an HTML page with the format /onthisday/mm/mm-dd.html

Where "mm" is the month as a numerical value and "dd" is the day also as a numerical value so for example, an on this day for 14 January would have a path and URL of /onthisday/01/01-14.html the following path would include the website's complete URL which would for the Fanz of Lena Zavaroni website be https://fanzoflenazavaroni.github.io/onthisday/01/01-14.html

There is also an HTML page I have called "/onthisday/sorry.html" which can be used if there is not an On This Day for a particular day, where you can explain that you have no known details for that day and provide the previous day's details and the next day's details or request details if there are details for the day that you are not aware of. this saves you from creating individual pages for each unknown date but you can create individual pages if you wish to.

I do not make use of the "sorry" HTML page but have it as a full back option I prefer to use the link to each page so that any comments left by visitors to the website are directly linked to the date in question which comments left on the "sorry" page would not be.

The code below can be placed in an HTML page or as on this website a markdown page called "[onthisday.md](https://github.com/FanzOfLenaZavaroni/fanzoflenazavaroni.github.io/blob/master/onthisday.md)" when it is viewed on the website it checks the "day" and "month" and takes the visitor to the related HTML page for the date.





`<script>
onload = function (){
var today = new Date();
var month = today.getMonth()+1;
var day = today.getDate();
var OnThisDay ='/onthisday/sorry.html';
if (month == '01' && day == '01') {
OnThisDay ='/onthisday/01/01-01.html';
}
if (month == '01' && day == '02') {
OnThisDay ='/onthisday/01/01-02.html';
}
if (month == '01' && day == '03') {
OnThisDay ='/onthisday/01/01-03.html';
}
if (month == '01' && day == '04') {
OnThisDay ='/onthisday/01/01-04.html';
}
if (month == '01' && day == '05') {
OnThisDay ='/onthisday/01/01-05.html';
}
if (month == '01' && day == '06') {
OnThisDay ='/onthisday/01/01-06.html';
}
if (month == '01' && day == '07') {
OnThisDay ='/onthisday/01/01-07.html';
}
if (month == '01' && day == '08') {
OnThisDay ='/onthisday/01/01-08.html';
}
if (month == '01' && day == '09') {
OnThisDay ='/onthisday/01/01-09.html';
}
if (month == '01' && day == '10') {
OnThisDay ='/onthisday/01/01-10.html';
}
if (month == '01' && day == '11') {
OnThisDay ='/onthisday/01/01-11.html';
}
if (month == '01' && day == '12') {
OnThisDay ='/onthisday/01/01-12.html';
}
if (month == '01' && day == '13') {
OnThisDay ='/onthisday/01/01-13.html';
}
if (month == '01' && day == '14') {
OnThisDay ='/onthisday/01/01-14.html';
}
if (month == '01' && day == '15') {
OnThisDay ='/onthisday/01/01-15.html';
}
if (month == '01' && day == '16') {
OnThisDay ='/onthisday/01/01-16.html';
}
if (month == '01' && day == '17') {
OnThisDay ='/onthisday/01/01-17.html';
}
if (month == '01' && day == '18') {
OnThisDay ='/onthisday/01/01-18.html';
}
if (month == '01' && day == '19') {
OnThisDay ='/onthisday/01/01-19.html';
}
if (month == '01' && day == '20') {
OnThisDay ='/onthisday/01/01-20.html';
}
if (month == '01' && day == '21') {
OnThisDay ='/onthisday/01/01-21.html';
}
if (month == '01' && day == '22') {
OnThisDay ='/onthisday/01/01-22.html';
}
if (month == '01' && day == '23') {
OnThisDay ='/onthisday/01/01-23.html';
}
if (month == '01' && day == '24') {
OnThisDay ='/onthisday/01/01-24.html';
}
if (month == '01' && day == '25') {
OnThisDay ='/onthisday/01/01-25.html';
}
if (month == '01' && day == '26') {
OnThisDay ='/onthisday/01/01-26.html';
}
if (month == '01' && day == '27') {
OnThisDay ='/onthisday/01/01-27.html';
}
if (month == '01' && day == '28') {
OnThisDay ='/onthisday/01/01-28.html';
}
if (month == '01' && day == '29') {
OnThisDay ='/onthisday/01/01-29.html';
}
if (month == '01' && day == '30') {
OnThisDay ='/onthisday/01/01-30.html';
}
if (month == '01' && day == '31') {
OnThisDay ='/onthisday/01/01-31.html';
}
if (month == '2' && day == '01') {
OnThisDay ='/onthisday/02/02-01.html';
}
if (month == '2' && day == '02') {
OnThisDay ='/onthisday/02/02-02.html';
}
if (month == '2' && day == '03') {
OnThisDay ='/onthisday/02/02-03.html';
}
if (month == '2' && day == '04') {
OnThisDay ='/onthisday/02/02-04.html';
}
if (month == '2' && day == '05') {
OnThisDay ='/onthisday/02/02-05.html';
}
if (month == '2' && day == '06') {
OnThisDay ='/onthisday/02/02-06.html';
}
if (month == '2' && day == '07') {
OnThisDay ='/onthisday/02/02-07.html';
}
if (month == '2' && day == '08') {
OnThisDay ='/onthisday/02/02-08.html';
}
if (month == '2' && day == '09') {
OnThisDay ='/onthisday/02/02-09.html';
}
if (month == '2' && day == '10') {
OnThisDay ='/onthisday/02/02-10.html';
}
if (month == '2' && day == '11') {
OnThisDay ='/onthisday/02/02-11.html';
}
if (month == '2' && day == '12') {
OnThisDay ='/onthisday/02/02-12.html';
}
if (month == '2' && day == '13') {
OnThisDay ='/onthisday/02/02-13.html';
}
if (month == '2' && day == '14') {
OnThisDay ='/onthisday/02/02-14.html';
}
if (month == '2' && day == '15') {
OnThisDay ='/onthisday/02/02-15.html';
}
if (month == '2' && day == '16') {
OnThisDay ='/onthisday/02/02-16.html';
}
if (month == '2' && day == '17') {
OnThisDay ='/onthisday/02/02-17.html';
}
if (month == '2' && day == '18') {
OnThisDay ='/onthisday/02/02-18.html';
}
if (month == '2' && day == '19') {
OnThisDay ='/onthisday/02/02-19.html';
}
if (month == '2' && day == '20') {
OnThisDay ='/onthisday/02/02-20.html';
}
if (month == '2' && day == '21') {
OnThisDay ='/onthisday/02/02-21.html';
}
if (month == '2' && day == '22') {
OnThisDay ='/onthisday/02/02-22.html';
}
if (month == '2' && day == '23') {
OnThisDay ='/onthisday/02/02-23.html';
}
if (month == '2' && day == '24') {
OnThisDay ='/onthisday/02/02-24.html';
}
if (month == '2' && day == '25') {
OnThisDay ='/onthisday/02/02-25.html';
}
if (month == '2' && day == '26') {
OnThisDay ='/onthisday/02/02-26.html';
}
if (month == '2' && day == '27') {
OnThisDay ='/onthisday/02/02-27.html';
}
if (month == '2' && day == '28') {
OnThisDay ='/onthisday/02/02-28.html';
}
if (month == '2' && day == '29') {
OnThisDay ='/onthisday/02/02-29.html';
}
if (month == '3' && day == '1') {
OnThisDay ='/onthisday/03/03-01.html';
}
if (month == '3' && day == '2') {
OnThisDay ='/onthisday/03/03-02.html';
}
if (month == '3' && day == '3') {
OnThisDay ='/onthisday/03/03-03.html';
}
if (month == '3' && day == '4') {
OnThisDay ='/onthisday/03/03-04.html';
}
if (month == '3' && day == '5') {
OnThisDay ='/onthisday/03/03-05.html';
}
if (month == '3' && day == '6') {
OnThisDay ='/onthisday/03/03-06.html';
}
if (month == '3' && day == '7') {
OnThisDay ='/onthisday/03/03-07.html';
}
if (month == '3' && day == '8') {
OnThisDay ='/onthisday/03/03-08.html';
}
if (month == '3' && day == '9') {
OnThisDay ='/onthisday/03/03-09.html';
}
if (month == '3' && day == '10') {
OnThisDay ='/onthisday/03/03-10.html';
}
if (month == '3' && day == '11') {
OnThisDay ='/onthisday/03/03-11.html';
}
if (month == '3' && day == '12') {
OnThisDay ='/onthisday/03/03-12.html';
}
if (month == '3' && day == '13') {
OnThisDay ='/onthisday/03/03-13.html';
}
if (month == '3' && day == '14') {
OnThisDay ='/onthisday/03/03-14.html';
}
if (month == '3' && day == '15') {
OnThisDay ='/onthisday/03/03-15.html';
}
if (month == '3' && day == '16') {
OnThisDay ='/onthisday/03/03-16.html';
}
if (month == '3' && day == '17') {
OnThisDay ='/onthisday/03/03-17.html';
}
if (month == '3' && day == '18') {
OnThisDay ='/onthisday/03/03-18.html';
}
if (month == '3' && day == '19') {
OnThisDay ='/onthisday/03/03-19.html';
}
if (month == '3' && day == '20') {
OnThisDay ='/onthisday/03/03-20.html';
}
if (month == '3' && day == '21') {
OnThisDay ='/onthisday/03/03-21.html';
}
if (month == '3' && day == '22') {
OnThisDay ='/onthisday/03/03-22.html';
}
if (month == '3' && day == '23') {
OnThisDay ='/onthisday/03/03-23.html';
}
if (month == '3' && day == '24') {
OnThisDay ='/onthisday/03/03-24.html';
}
if (month == '3' && day == '25') {
OnThisDay ='/onthisday/03/03-25.html';
}
if (month == '3' && day == '26') {
OnThisDay ='/onthisday/03/03-26.html';
}
if (month == '3' && day == '27') {
OnThisDay ='/onthisday/03/03-27.html';
}
if (month == '3' && day == '28') {
OnThisDay ='/onthisday/03/03-28.html';
}
if (month == '3' && day == '29') {
OnThisDay ='/onthisday/03/03-29.html';
}
if (month == '3' && day == '30') {
OnThisDay ='/onthisday/03/03-30.html';
}
if (month == '3' && day == '31') {
OnThisDay ='/onthisday/03/03-31.html';
}
if (month == '04' && day == '01') {
OnThisDay ='/onthisday/04/04-01.html';
}
if (month == '04' && day == '02') {
OnThisDay ='/onthisday/04/04-02.html';
}
if (month == '04' && day == '03') {
OnThisDay ='/onthisday/04/04-03.html';
}
if (month == '04' && day == '04') {
OnThisDay ='/onthisday/04/04-04.html';
}
if (month == '04' && day == '05') {
OnThisDay ='/onthisday/04/04-05.html';
}
if (month == '04' && day == '06') {
OnThisDay ='/onthisday/04/04-06.html';
}
if (month == '04' && day == '07') {
OnThisDay ='/onthisday/04/04-07.html';
}
if (month == '04' && day == '08') {
OnThisDay ='/onthisday/04/04-08.html';
}
if (month == '04' && day == '09') {
OnThisDay ='/onthisday/04/04-09.html';
}
if (month == '04' && day == '10') {
OnThisDay ='/onthisday/04/04-10.html';
}
if (month == '04' && day == '11') {
OnThisDay ='/onthisday/04/04-11.html';
}
if (month == '04' && day == '12') {
OnThisDay ='/onthisday/04/04-12.html';
}
if (month == '04' && day == '13') {
OnThisDay ='/onthisday/04/04-13.html';
}
if (month == '04' && day == '14') {
OnThisDay ='/onthisday/04/04-14.html';
}
if (month == '04' && day == '15') {
OnThisDay ='/onthisday/04/04-15.html';
}
if (month == '04' && day == '16') {
OnThisDay ='/onthisday/04/04-16.html';
}
if (month == '04' && day == '17') {
OnThisDay ='/onthisday/04/04-17.html';
}
if (month == '04' && day == '18') {
OnThisDay ='/onthisday/04/04-18.html';
}
if (month == '04' && day == '19') {
OnThisDay ='/onthisday/04/04-19.html';
}
if (month == '04' && day == '20') {
OnThisDay ='/onthisday/04/04-20.html';
}
if (month == '04' && day == '21') {
OnThisDay ='/onthisday/04/04-21.html';
}
if (month == '04' && day == '22') {
OnThisDay ='/onthisday/04/04-22.html';
}
if (month == '04' && day == '23') {
OnThisDay ='/onthisday/04/04-23.html';
}
if (month == '04' && day == '24') {
OnThisDay ='/onthisday/04/04-24.html';
}
if (month == '04' && day == '25') {
OnThisDay ='/onthisday/04/04-25.html';
}
if (month == '04' && day == '26') {
OnThisDay ='/onthisday/04/04-26.html';
}
if (month == '04' && day == '27') {
OnThisDay ='/onthisday/04/04-27.html';
}
if (month == '04' && day == '28') {
OnThisDay ='/onthisday/04/04-28.html';
}
if (month == '04' && day == '29') {
OnThisDay ='/onthisday/04/04-29.html';
}
if (month == '04' && day == '30') {
OnThisDay ='/onthisday/04/04-30.html';
}
if (month == '05' && day == '01') {
OnThisDay ='/onthisday/05/05-01.html';
}
if (month == '05' && day == '02') {
OnThisDay ='/onthisday/05/05-02.html';
}
if (month == '05' && day == '03') {
OnThisDay ='/onthisday/05/05-03.html';
}
if (month == '05' && day == '04') {
OnThisDay ='/onthisday/05/05-04.html';
}
if (month == '05' && day == '05') {
OnThisDay ='/onthisday/05/05-05.html';
}
if (month == '05' && day == '06') {
OnThisDay ='/onthisday/05/05-06.html';
}
if (month == '05' && day == '07') {
OnThisDay ='/onthisday/05/05-07.html';
}
if (month == '05' && day == '08') {
OnThisDay ='/onthisday/05/05-08.html';
}
if (month == '05' && day == '09') {
OnThisDay ='/onthisday/05/05-09.html';
}
if (month == '05' && day == '10') {
OnThisDay ='/onthisday/05/05-10.html';
}
if (month == '05' && day == '11') {
OnThisDay ='/onthisday/05/05-11.html';
}
if (month == '05' && day == '12') {
OnThisDay ='/onthisday/05/05-12.html';
}
if (month == '05' && day == '13') {
OnThisDay ='/onthisday/05/05-13.html';
}
if (month == '05' && day == '14') {
OnThisDay ='/onthisday/05/05-14.html';
}
if (month == '05' && day == '15') {
OnThisDay ='/onthisday/05/05-15.html';
}
if (month == '05' && day == '16') {
OnThisDay ='/onthisday/05/05-16.html';
}
if (month == '05' && day == '17') {
OnThisDay ='/onthisday/05/05-17.html';
}
if (month == '05' && day == '18') {
OnThisDay ='/onthisday/05/05-18.html';
}
if (month == '05' && day == '19') {
OnThisDay ='/onthisday/05/05-19.html';
}
if (month == '05' && day == '20') {
OnThisDay ='/onthisday/05/05-20.html';
}
if (month == '05' && day == '21') {
OnThisDay ='/onthisday/05/05-21.html';
}
if (month == '05' && day == '22') {
OnThisDay ='/onthisday/05/05-22.html';
}
if (month == '05' && day == '23') {
OnThisDay ='/onthisday/05/05-23.html';
}
if (month == '05' && day == '24') {
OnThisDay ='/onthisday/05/05-24.html';
}
if (month == '05' && day == '25') {
OnThisDay ='/onthisday/05/05-25.html';
}
if (month == '05' && day == '26') {
OnThisDay ='/onthisday/05/05-26.html';
}
if (month == '05' && day == '27') {
OnThisDay ='/onthisday/05/05-27.html';
}
if (month == '05' && day == '28') {
OnThisDay ='/onthisday/05/05-28.html';
}
if (month == '05' && day == '29') {
OnThisDay ='/onthisday/05/05-29.html';
}
if (month == '05' && day == '30') {
OnThisDay ='/onthisday/05/05-30.html';
}
if (month == '05' && day == '31') {
OnThisDay ='/onthisday/05/05-31.html';
}
if (month == '6' && day == '01') {
OnThisDay ='/onthisday/06/06-01.html';
}
if (month == '6' && day == '02') {
OnThisDay ='/onthisday/06/06-02.html';
}
if (month == '6' && day == '03') {
OnThisDay ='/onthisday/06/06-03.html';
}
if (month == '6' && day == '04') {
OnThisDay ='/onthisday/06/06-04.html';
}
if (month == '6' && day == '05') {
OnThisDay ='/onthisday/06/06-05.html';
}
if (month == '6' && day == '06') {
OnThisDay ='/onthisday/06/06-06.html';
}
if (month == '6' && day == '07') {
OnThisDay ='/onthisday/06/06-07.html';
}
if (month == '6' && day == '08') {
OnThisDay ='/onthisday/06/06-08.html';
}
if (month == '6' && day == '09') {
OnThisDay ='/onthisday/06/06-09.html';
}
if (month == '6' && day == '10') {
OnThisDay ='/onthisday/06/06-10.html';
}
if (month == '6' && day == '11') {
OnThisDay ='/onthisday/06/06-11.html';
}
if (month == '6' && day == '12') {
OnThisDay ='/onthisday/06/06-12.html';
}
if (month == '6' && day == '13') {
OnThisDay ='/onthisday/06/06-13.html';
}
if (month == '6' && day == '14') {
OnThisDay ='/onthisday/06/06-14.html';
}
if (month == '6' && day == '15') {
OnThisDay ='/onthisday/06/06-15.html';
}
if (month == '6' && day == '16') {
OnThisDay ='/onthisday/06/06-16.html';
}
if (month == '6' && day == '17') {
OnThisDay ='/onthisday/06/06-17.html';
}
if (month == '6' && day == '18') {
OnThisDay ='/onthisday/06/06-18.html';
}
if (month == '6' && day == '19') {
OnThisDay ='/onthisday/06/06-19.html';
}
if (month == '6' && day == '20') {
OnThisDay ='/onthisday/06/06-20.html';
}
if (month == '6' && day == '21') {
OnThisDay ='/onthisday/06/06-21.html';
}
if (month == '6' && day == '22') {
OnThisDay ='/onthisday/06/06-22.html';
}
if (month == '6' && day == '23') {
OnThisDay ='/onthisday/06/06-23.html';
}
if (month == '6' && day == '24') {
OnThisDay ='/onthisday/06/06-24.html';
}
if (month == '6' && day == '25') {
OnThisDay ='/onthisday/06/06-25.html';
}
if (month == '6' && day == '26') {
OnThisDay ='/onthisday/06/06-26.html';
}
if (month == '6' && day == '27') {
OnThisDay ='/onthisday/06/06-27.html';
}
if (month == '6' && day == '28') {
OnThisDay ='/onthisday/06/06-28.html';
}
if (month == '6' && day == '29') {
OnThisDay ='/onthisday/06/06-29.html';
}
if (month == '6' && day == '30') {
OnThisDay ='/onthisday/06/06-30.html';
}
if (month == '7' && day == '01') {
OnThisDay ='/onthisday/07/07-01.html';
}
if (month == '7' && day == '02') {
OnThisDay ='/onthisday/07/07-02.html';
}
if (month == '7' && day == '03') {
OnThisDay ='/onthisday/07/07-03.html';
}
if (month == '7' && day == '04') {
OnThisDay ='/onthisday/07/07-04.html';
}
if (month == '7' && day == '05') {
OnThisDay ='/onthisday/07/07-05.html';
}
if (month == '7' && day == '06') {
OnThisDay ='/onthisday/07/07-06.html';
}
if (month == '7' && day == '07') {
OnThisDay ='/onthisday/07/07-07.html';
}
if (month == '7' && day == '08') {
OnThisDay ='/onthisday/07/07-08.html';
}
if (month == '7' && day == '09') {
OnThisDay ='/onthisday/07/07-09.html';
}
if (month == '7' && day == '10') {
OnThisDay ='/onthisday/07/07-10.html';
}
if (month == '7' && day == '11') {
OnThisDay ='/onthisday/07/07-11.html';
}
if (month == '7' && day == '12') {
OnThisDay ='/onthisday/07/07-12.html';
}
if (month == '7' && day == '13') {
OnThisDay ='/onthisday/07/07-13.html';
}
if (month == '7' && day == '14') {
OnThisDay ='/onthisday/07/07-14.html';
}
if (month == '7' && day == '15') {
OnThisDay ='/onthisday/07/07-15.html';
}
if (month == '7' && day == '16') {
OnThisDay ='/onthisday/07/07-16.html';
}
if (month == '7' && day == '17') {
OnThisDay ='/onthisday/07/07-17.html';
}
if (month == '7' && day == '18') {
OnThisDay ='/onthisday/07/07-18.html';
}
if (month == '7' && day == '19') {
OnThisDay ='/onthisday/07/07-19.html';
}
if (month == '7' && day == '20') {
OnThisDay ='/onthisday/07/07-20.html';
}
if (month == '7' && day == '21') {
OnThisDay ='/onthisday/07/07-21.html';
}
if (month == '7' && day == '22') {
OnThisDay ='/onthisday/07/07-22.html';
}
if (month == '7' && day == '23') {
OnThisDay ='/onthisday/07/07-23.html';
}
if (month == '7' && day == '24') {
OnThisDay ='/onthisday/07/07-24.html';
}
if (month == '7' && day == '25') {
OnThisDay ='/onthisday/07/07-25.html';
}
if (month == '7' && day == '26') {
OnThisDay ='/onthisday/07/07-26.html';
}
if (month == '7' && day == '27') {
OnThisDay ='/onthisday/07/07-27.html';
}
if (month == '7' && day == '28') {
OnThisDay ='/onthisday/07/07-28.html';
}
if (month == '7' && day == '29') {
OnThisDay ='/onthisday/07/07-29.html';
}
if (month == '7' && day == '30') {
OnThisDay ='/onthisday/07/07-30.html';
}
if (month == '7' && day == '31') {
OnThisDay ='/onthisday/07/07-31.html';
}
if (month == '8' && day == '01') {
OnThisDay ='/onthisday/08/08-01.html';
}
if (month == '8' && day == '02') {
OnThisDay ='/onthisday/08/08-02.html';
}
if (month == '8' && day == '03') {
OnThisDay ='/onthisday/08/08-03.html';
}
if (month == '8' && day == '04') {
OnThisDay ='/onthisday/08/08-04.html';
}
if (month == '8' && day == '05') {
OnThisDay ='/onthisday/08/08-05.html';
}
if (month == '8' && day == '06') {
OnThisDay ='/onthisday/08/08-06.html';
}
if (month == '8' && day == '07') {
OnThisDay ='/onthisday/08/08-07.html';
}
if (month == '8' && day == '08') {
OnThisDay ='/onthisday/08/08-08.html';;
}
if (month == '8' && day == '09') {
OnThisDay ='/onthisday/08/08-09.html';
}
if (month == '8' && day == '10') {
OnThisDay ='/onthisday/08/08-10.html';
}
if (month == '8' && day == '11') {
OnThisDay ='/onthisday/08/08-11.html';
}
if (month == '8' && day == '12') {
OnThisDay ='/onthisday/08/08-12.html';
}
if (month == '8' && day == '13') {
OnThisDay ='/onthisday/08/08-13.html';
}
if (month == '8' && day == '14') {
OnThisDay ='/onthisday/08/08-14.html';
}
if (month == '8' && day == '15') {
OnThisDay ='/onthisday/08/08-15.html';
}
if (month == '8' && day == '16') {
OnThisDay ='/onthisday/08/08-16.html';
}
if (month == '8' && day == '17') {
OnThisDay ='/onthisday/08/08-17.html';
}
if (month == '8' && day == '18') {
OnThisDay ='/onthisday/08/08-18.html';
}
if (month == '8' && day == '19') {
OnThisDay ='/onthisday/08/08-19.html';
}
if (month == '8' && day == '20') {
OnThisDay ='/onthisday/08/08-20.html';
}
if (month == '8' && day == '21') {
OnThisDay ='/onthisday/08/08-21.html';
}
if (month == '8' && day == '22') {
OnThisDay ='/onthisday/08/08-22.html';
}
if (month == '8' && day == '23') {
OnThisDay ='/onthisday/08/08-23.html';
}
if (month == '8' && day == '24') {
OnThisDay ='/onthisday/08/08-24.html';
}
if (month == '8' && day == '25') {
OnThisDay ='/onthisday/08/08-25.html';
}
if (month == '8' && day == '26') {
OnThisDay ='/onthisday/08/08-26.html';
}
if (month == '8' && day == '27') {
OnThisDay ='/onthisday/08/08-27.html';
}
if (month == '8' && day == '28') {
OnThisDay ='/onthisday/08/08-28.html';
}
if (month == '8' && day == '29') {
OnThisDay ='/onthisday/08/08-29.html';
}
if (month == '8' && day == '30') {
OnThisDay ='/onthisday/08/08-30.html';
}
if (month == '8' && day == '31') {
OnThisDay ='/onthisday/08/08-31.html';
}
if (month == '9' && day == '01') {
OnThisDay ='/onthisday/09/09-01.html';
}
if (month == '9' && day == '02') {
OnThisDay ='/onthisday/09/09-02.html';
}
if (month == '9' && day == '03') {
OnThisDay ='/onthisday/09/09-03.html';
}
if (month == '9' && day == '04') {
OnThisDay ='/onthisday/09/09-04.html';
}
if (month == '9' && day == '05') {
OnThisDay ='/onthisday/09/09-05.html';
}
if (month == '9' && day == '06') {
OnThisDay ='/onthisday/09/09-06.html';
}
if (month == '9' && day == '07') {
OnThisDay ='/onthisday/09/09-07.html';
}
if (month == '9' && day == '08') {
OnThisDay ='/onthisday/09/09-08.html';
}
if (month == '9' && day == '09') {
OnThisDay ='/onthisday/09/09-09.html';
}
if (month == '9' && day == '10') {
OnThisDay ='/onthisday/09/09-10.html';
}
if (month == '9' && day == '11') {
OnThisDay ='/onthisday/09/09-11.html';
}
if (month == '9' && day == '12') {
OnThisDay ='/onthisday/09/09-12.html';
}
if (month == '9' && day == '13') {
OnThisDay ='/onthisday/09/09-13.html';
}
if (month == '9' && day == '14') {
OnThisDay ='/onthisday/09/09-14.html';
}
if (month == '9' && day == '15') {
OnThisDay ='/onthisday/09/09-15.html';
}
if (month == '9' && day == '16') {
OnThisDay ='/onthisday/09/09-16.html';
}
if (month == '9' && day == '17') {
OnThisDay ='/onthisday/09/09-17.html';
}
if (month == '9' && day == '18') {
OnThisDay ='/onthisday/09/09-18.html';
}
if (month == '9' && day == '19') {
OnThisDay ='/onthisday/09/09-19.html';
}
if (month == '9' && day == '20') {
OnThisDay ='/onthisday/09/09-20.html';
}
if (month == '9' && day == '21') {
OnThisDay ='/onthisday/09/09-21.html';
}
if (month == '9' && day == '22') {
OnThisDay ='/onthisday/09/09-22.html';
}
if (month == '9' && day == '23') {
OnThisDay ='/onthisday/09/09-23.html';
}
if (month == '9' && day == '24') {
OnThisDay ='/onthisday/09/09-24.html';
}
if (month == '9' && day == '25') {
OnThisDay ='/onthisday/09/09-25.html';
}
if (month == '9' && day == '26') {
OnThisDay ='/onthisday/09/09-26.html';
}
if (month == '9' && day == '27') {
OnThisDay ='/onthisday/09/09-27.html';
}
if (month == '9' && day == '28') {
OnThisDay ='/onthisday/09/09-28.html';
}
if (month == '9' && day == '29') {
OnThisDay ='/onthisday/09/09-29.html';
}
if (month == '9' && day == '30') {
OnThisDay ='/onthisday/09/09-30.html';
}
if (month == '10' && day == '01') {
OnThisDay ='/onthisday/10/10-01.html';
}
if (month == '10' && day == '02') {
OnThisDay ='/onthisday/10/10-02.html';
}
if (month == '10' && day == '03') {
OnThisDay ='/onthisday/10/10-03.html';
}
if (month == '10' && day == '04') {
OnThisDay ='/onthisday/10/10-04.html';
}
if (month == '10' && day == '05') {
OnThisDay ='/onthisday/10/10-05.html';
}
if (month == '10' && day == '06') {
OnThisDay ='/onthisday/10/10-06.html';
}
if (month == '10' && day == '07') {
OnThisDay ='/onthisday/10/10-07.html';
}
if (month == '10' && day == '08') {
OnThisDay ='/onthisday/10/10-08.html';
}
if (month == '10' && day == '09') {
OnThisDay ='/onthisday/10/10-09.html';
}
if (month == '10' && day == '10') {
OnThisDay ='/onthisday/10/10-10.html';
}
if (month == '10' && day == '11') {
OnThisDay ='/onthisday/10/10-11.html';
}
if (month == '10' && day == '12') {
OnThisDay ='/onthisday/10/10-12.html';
}
if (month == '10' && day == '13') {
OnThisDay ='/onthisday/10/10-13.html';
}
if (month == '10' && day == '14') {
OnThisDay ='/onthisday/10/10-14.html';
}
if (month == '10' && day == '15') {
OnThisDay ='/onthisday/10/10-15.html';
}
if (month == '10' && day == '16') {
OnThisDay ='/onthisday/10/10-16.html';
}
if (month == '10' && day == '17') {
OnThisDay ='/onthisday/10/10-17.html';
}
if (month == '10' && day == '18') {
OnThisDay ='/onthisday/10/10-18.html';
}
if (month == '10' && day == '19') {
OnThisDay ='/onthisday/10/10-19.html';
}
if (month == '10' && day == '20') {
OnThisDay ='/onthisday/10/10-20.html';
}
if (month == '10' && day == '21') {
OnThisDay ='/onthisday/10/10-21.html';
}
if (month == '10' && day == '22') {
OnThisDay ='/onthisday/10/10-22.html';
}
if (month == '10' && day == '23') {
OnThisDay ='/onthisday/10/10-23.html';
}
if (month == '10' && day == '24') {
OnThisDay ='/onthisday/10/10-24.html';
}
if (month == '10' && day == '25') {
OnThisDay ='/onthisday/10/10-25.html';
}
if (month == '10' && day == '26') {
OnThisDay ='/onthisday/10/10-26.html';
}
if (month == '10' && day == '27') {
OnThisDay ='/onthisday/10/10-27.html';
}
if (month == '10' && day == '28') {
OnThisDay ='/onthisday/10/10-28.html';
}
if (month == '10' && day == '29') {
OnThisDay ='/onthisday/10/10-29.html';
}
if (month == '10' && day == '30') {
OnThisDay ='/onthisday/10/10-30.html';
}
if (month == '10' && day == '31') {
OnThisDay ='/onthisday/10/10-31.html';
}
if (month == '11' && day == '01') {
OnThisDay ='/onthisday/11/11-01.html';
}
if (month == '11' && day == '02') {
OnThisDay ='/onthisday/11/11-02.html';
}
if (month == '11' && day == '03') {
OnThisDay ='/onthisday/11/11-03.html';
}
if (month == '11' && day == '04') {
OnThisDay ='/onthisday/11/11-04.html';
}
if (month == '11' && day == '05') {
OnThisDay ='/onthisday/11/11-05.html';
}
if (month == '11' && day == '06') {
OnThisDay ='/onthisday/11/11-06.html';
}
if (month == '11' && day == '07') {
OnThisDay ='/onthisday/11/11-07.html';
}
if (month == '11' && day == '08') {
OnThisDay ='/onthisday/11/11-08.html';
}
if (month == '11' && day == '09') {
OnThisDay ='/onthisday/11/11-09.html';
}
if (month == '11' && day == '10') {
OnThisDay ='/onthisday/11/11-10.html';
}
if (month == '11' && day == '11') {
OnThisDay ='/onthisday/11/11-11.html';
}
if (month == '11' && day == '12') {
OnThisDay ='/onthisday/11/11-10.html';
}
if (month == '11' && day == '13') {
OnThisDay ='/onthisday/11/11-13.html';
}
if (month == '11' && day == '14') {
OnThisDay ='/onthisday/11/11-14.html';
}
if (month == '11' && day == '15') {
OnThisDay ='/onthisday/11/11-15.html';
}
if (month == '11' && day == '16') {
OnThisDay ='/onthisday/11/11-16.html';
}
if (month == '11' && day == '17') {
OnThisDay ='/onthisday/11/11-17.html';
}
if (month == '11' && day == '18') {
OnThisDay ='/onthisday/11/11-18.html';
}
if (month == '11' && day == '19') {
OnThisDay ='/onthisday/11/11-19.html';
}
if (month == '11' && day == '20') {
OnThisDay ='/onthisday/11/11-20.html';
}
if (month == '11' && day == '21') {
OnThisDay ='/onthisday/11/11-21.html';
}
if (month == '11' && day == '22') {
OnThisDay ='/onthisday/11/11-22.html';
}
if (month == '11' && day == '23') {
OnThisDay ='/onthisday/11/11-23.html';
}
if (month == '11' && day == '24') {
OnThisDay ='/onthisday/11/11-24.html';
}
if (month == '11' && day == '25') {
OnThisDay ='/onthisday/11/11-25.html';
}
if (month == '11' && day == '26') {
OnThisDay ='/onthisday/11/11-26.html';
}
if (month == '11' && day == '27') {
OnThisDay ='/onthisday/11/11-27.html';
}
if (month == '11' && day == '28') {
OnThisDay ='/onthisday/11/11-28.html';
}
if (month == '11' && day == '29') {
OnThisDay ='/onthisday/11/11-29.html';
}
if (month == '11' && day == '30') {
OnThisDay ='/onthisday/11/11-30.html';
}
if (month == '12' && day == '01') {
OnThisDay ='/onthisday/12/12-01.html';
}
if (month == '12' && day == '02') {
OnThisDay ='/onthisday/12/12-02.html';
}
if (month == '12' && day == '03') {
OnThisDay ='/onthisday/12/12-03.html';
}
if (month == '12' && day == '04') {
OnThisDay ='/onthisday/12/12-04.html';
}
if (month == '12' && day == '05') {
OnThisDay ='/onthisday/12/12-05.html';
}
if (month == '12' && day == '06') {
OnThisDay ='/onthisday/12/12-06.html';
}
if (month == '12' && day == '07') {
OnThisDay ='/onthisday/12/12-07.html';
}
if (month == '12' && day == '08') {
OnThisDay ='/onthisday/12/12-08.html';
}
if (month == '12' && day == '09') {
OnThisDay ='/onthisday/12/12-09.html';
}
if (month == '12' && day == '10') {
OnThisDay ='/onthisday/12/12-10.html';
}
if (month == '12' && day == '11') {
OnThisDay ='/onthisday/12/12-11.html';
}
if (month == '12' && day == '12') {
OnThisDay ='/onthisday/12/12-12.html';
}
if (month == '12' && day == '13') {
OnThisDay ='/onthisday/12/12-13.html';
}
if (month == '12' && day == '14') {
OnThisDay ='/onthisday/12/12-14.html';
}
if (month == '12' && day == '15') {
OnThisDay ='/onthisday/12/12-15.html';
}
if (month == '12' && day == '16') {
OnThisDay ='/onthisday/12/12-16.html';
}
if (month == '12' && day == '17') {
OnThisDay ='/onthisday/12/12-17.html';
}
if (month == '12' && day == '18') {
OnThisDay ='/onthisday/12/12-18.html';
}
if (month == '12' && day == '19') {
OnThisDay ='/onthisday/12/12-19.html';
}
if (month == '12' && day == '20') {
OnThisDay ='/onthisday/12/12-20.html';
}
if (month == '12' && day == '21') {
OnThisDay ='/onthisday/12/12-21.html';
}
if (month == '12' && day == '22') {
OnThisDay ='/onthisday/12/12-22.html';
}
if (month == '12' && day == '23') {
OnThisDay ='/onthisday/12/12-23.html';
}
if (month == '12' && day == '24') {
OnThisDay ='/onthisday/12/12-24.html';
}
if (month == '12' && day == '25') {
OnThisDay ='/onthisday/12/12-25.html';
}
if (month == '12' && day == '26') {
OnThisDay ='/onthisday/12/12-26.html';
}
if (month == '12' && day == '27') {
OnThisDay ='/onthisday/12/12-27.html';
}
if (month == '12' && day == '28') {
OnThisDay ='/onthisday/12/12-28.html';
}
if (month == '12' && day == '29') {
OnThisDay ='/onthisday/12/12-29.html';
}
if (month == '12' && day == '30') {
OnThisDay ='/onthisday/12/12-30.html';
}
if (month == '12' && day == '31') {
OnThisDay ='/onthisday/12/12-31.html';
}
window.location.href = OnThisDay;
}
</script>`