The script below checks for the current day and month and then jumps to an HTML page with the format /onthisday/mm/mm-dd

Where "mm" is the month as a numerical value and "dd" is the day also as a numerical value so for example, an on this day for 14 January would have a path and URL of /onthisday/01/01-14.html the following path would include the website's complete URL which would for the Fanz of Lena Zavaroni website be https://fanzoflenazavaroni.github.io/onthisday/01/01-14

The code below can be placed in an HTML page or as on this website a markdown page called "[onthisday.md](https://github.com/FanzOfLenaZavaroni/fanzoflenazavaroni.github.io/blob/master/onthisday.md)" when it is viewed on the website it checks the "day" and "month" and takes the visitor to the related HTML page for the date.

```<script>
onload = function () {
  const today = new Date();
  const month = String(today.getMonth() + 1).padStart(2, '0');
  const day = String(today.getDate()).padStart(2, '0');

  window.location.href = `/onthisday/${month}/${month}-${day}`;
}
</script>```
