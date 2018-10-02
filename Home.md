## HOW to use this guide
   * Launch Javascript console in your browser [Firefox](https://developer.mozilla.org/pl/docs/Narzędzia/Debugger) | [Chrome](https://developers.google.com/web/tools/chrome-devtools/)
   * paste the piece of code and see how it works
   * play with it, experiment, break things

---

# AJAX is life

**AJAX** jest zbiorczą nazwą mechanizmu komunikowania się z serwerem aplikacji za pomocą Javascriptu, bez konieczności przeładowania całej strony [wikipedia](https://pl.wikipedia.org/wiki/AJAX).

## Przykładowy przebieg komunikacji
1. Strona ładuje tabelę z danymi
2. Po kliknięciu przycisku "pokaż więcej" do serwera zostaje przesłane żądanie GET zwracające kolejne rekordy w formacie JSON
3. Po otrzymaniu odpowiedzi z rekordami z serwera (zazwyczaj w formacie JSON lub XML) rekordy są dodawane do istniejącej tabeli 

## Podstawowe użycie

### GET

````javascript
var request = new XMLHttpRequest();
request.open('GET', '/my/url', true);

request.onload = function _ajaxOnLoadCallback() {
  if (request.status >= 200 && request.status < 400) {
    var resp = request.responseText;
	  console.log("All good, incoming transmission:", resp)
  } else {
    // We reached our target server, but it returned an error

  }
};

request.onerror = function _ajaxOnErrorCallback() {
  console.log('ALWAYS WRITE ERROR HANDLING!');
};

request.send(); // sending the request
````


### POST
````javascript
var request = new XMLHttpRequest();
request.open('POST', '/my/url', true);
request.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded; charset=UTF-8');
request.send(data);
````

### Co z tym JSONem
W HTTP dane przesyłane i odbierane są zwykłym tekstem, więc jeśli mamy jakąś bardziej skomplikowaną strukturę danych (np. słownik) to musimy ją jakoś zamienić ([zserializować](https://developer.mozilla.org/en-US/docs/Glossary/Serialization)) na zwykły tekst. Można to zrobić na kilka sposobów, np. urlencode, JSON.

JSON:
````
{ "dupa" : "ja sia", "gruba" : "kasia" }
````

URLEncode:
````
dupa=ja%20sia&gruba=kasia
````

Kodowanie / dekodowanie odbywa się za pomocą metod:

````javascript
const obiekt_do_zakodowania = { "dupa" : "ja sia", "gruba" : "kasia" };
const tekst_zakodowany = JSON.stringify()
````

Jeśli popatrzysz na inspektora to zobaczysz jaka jest między nimi różnica.

Co istotne, to ustawić odpowiednie nagłówki dla określonego typu, bo na tej podstawie serwer wie jak obsłużyć te dane, które otrzymuje.

````
Content-Type:
Accept-content-type: 
````


## UWAGI
Jeśli łączysz się z hostem innym niż obecny lub używasz innego portu, np. próbujesz ze strony google.com dostać się na onet.pl to przeglądarka zablokuje takie połączenie ze względów bezpieczeństwa. Aby przeglądarka umożliwiła połączenie, serwer docelowy musi zwrócić odpowiednie nagłówki [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), zazwyczaj jest to:

````
Access-Control-Allow-Origin: https://amazing.site
````

### Alternatywy

* Fetch
* Websockets
* Promises

### Fetch API
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) jest nowocześniejszym podejściem do AJAXa, które zwraca [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) (warto poczytać [dlaczego używanie promise jest lepsze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises#Chaining) od callbacków).

````javascript
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
`````

W przypadku wysyłania zapytań pod inne domeny niż ta na której znajduje się skrypt należy liczyć się z tym, że mogą nam zginąć ciastka, więc jeśli używamy ich do trzymania sesji, to musimy dodać specjalne nagłówki do zapytania, szczegóły w MDN:

* [dla fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Supplying_request_options)
* [dla XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials)

Jak widać fetch posiada całkiem pokaźną listę opcji. Warto je sprawdzić:
````javascript
postData(`http://example.com/answer`, {answer: 42})
  .then(data => console.log(JSON.stringify(data))) // JSON-string from `response.json()` call
  .catch(error => console.error(error));

function postData(url = ``, data = {}) {
  // Default options are marked with *
    return fetch(url, {
        method: "POST", // *GET, POST, PUT, DELETE, etc.
        mode: "cors", // no-cors, cors, *same-origin
        cache: "no-cache", // *default, no-cache, reload, force-cache, only-if-cached
        credentials: "same-origin", // include, same-origin, *omit
        headers: {
            "Content-Type": "application/json; charset=utf-8",
            // "Content-Type": "application/x-www-form-urlencoded",
        },
        redirect: "follow", // manual, *follow, error
        referrer: "no-referrer", // no-referrer, *client
        body: JSON.stringify(data), // body data type must match "Content-Type" header
    })
    .then(response => response.json()); // parses response to JSON
}
````

### Otwórz konsolę i pobaw się kodem powyżej