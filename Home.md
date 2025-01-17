# Ispitivanje programskog rješenja

_dio 2. revizije_

U ovom poglavlju je potrebno opisati provedbu ispitivanja implementiranih funkcionalnosti
na razini komponenti i na razini cijelog sustava s prikazom odabranih ispitnih
slučajeva. Studenti trebaju ispitati temeljnu funkcionalnost i rubne uvjete.


## Ispitivanje komponenti

Cilj ispitivanja komponenti je provjera osnovnih funkcionalnosti implementiranih u razredima sustava. Ovdje je potrebno izolirati svaku komponentu kako bi se testirala njezina ispravnost i reakcija na različite scenarije.

**Zadaci:**

1. Razviti minimalno 6 ispitnih slučajeva koji obuhvaćaju:

* **Redovne slučajeve**: testiranje uobičajenog ponašanja funkcionalnosti.

* **Rubne uvjete**: provjera ulaznih podataka na granici valjanosti.

* **Izazivanje pogreške** (exception throwing): testiranje reakcije na iznimke.

* **Nepostojeće funkcionalnosti**: provjera reakcije na poziv neimplementirane funkcionalnosti.

**Struktura ispitivanja:**

1. Za svaki ispitni slučaj potrebno je:

1. Opišite funkcionalnost koju testirate (npr. dodavanje korisnika, validacija podataka).

*  Navedite ispitni slučaj:

*   Ulazne podatke.

*  Očekivane rezultate.

*  Dobivene rezultate (prolaz/pad ispitivanja).

3. Opišite postupak prvođenja ispitivanja

4. U Gitu moraju biti dostupni izvorni kodovi ispitnih slučajeva.

## Ispitivanje sustava

Cilj ispitivanja sustava je testiranje ponašanja cijelog sustava u uvjetima stvarnog korištenja, uz posebnu pažnju na međusobnu povezanost svih komponenti. Ispitivanje treba obuhvatiti sve aspekte sustava i njegovu interakciju s korisnicima.

**Zadaci:**

Razviti minimalno **4 ispitna slučaja** koji obuhvaćaju:

* **Redovne slučajeve**: očekivano ponašanje sustava.

*  **Rubne uvjete**: reakcija sustava na granične ulaze.

* **Poziv nepostojećih funkcionalnosti**: testiranje kako sustav reagira na neimplementirane ili neispravne funkcije.

**Struktura ispitnih slučajeva za Selenium:**

**1. Ulazi:**

*  Konkretni podaci koji se unose u sustav (npr. korisničko ime i lozinka za prijavu).

*  Simulacija korisničkih akcija (klikanje, unos teksta, navigacija).

**2. Koraci ispitivanja:**

Npr. Detaljan opis koraka koje Selenium izvršava:

1. Otvoriti aplikaciju u pregledniku.

1. Unijeti podatke u formu.

1. Kliknuti na gumb za potvrdu.

1. Verificirati očekivane rezultate (npr. prijava uspješna).

**3. Očekivani izlaz:**

*  Očekivani rezultat ispitivanja (npr. korisnik preusmjeren na početnu stranicu nakon prijave).

**4.  Dobiveni izlaz:**

* Priložiti logove, screenshotove ili izvještaje s generiranim rezultatima (npr. iz JUnit-a ili Selenija).

**Alati za ispitivanje sustava:**

* **Selenium IDE** ili prikladan obzirom na vaše razvojno okruženje:

*  * Jednostavan alat za snimanje korisničkih akcija u pregledniku i automatsko ponavljanje testova.

*  * Preporučuje se za osnovne ispitne slučajeve.

* **Selenium WebDriver:**

* * Omogućuje pisanje naprednih testova u različitim programskim jezicima (Java, Python, C#).

* * Preporučuje se za složenije testove, koji zahtijevaju detaljno prilagodbu i automatizaciju.

**Primjeri ispitivanja sa Seleniumom:**

***

**1. Formular za prijavu:**

 Ulaz: Web Stranica: https://progici2front-62a5e06d95e8.herokuapp.com , 
       Email = "imeprezime@gmail.com", Lozinka = "**********".


***


- **Koraci**:
 1. Otvoriti aplikaciju na zadanoj adresi
 1. Kliknuti gumb za prijavu
 1. Odabrati prijavu preko google-a
 1. Unijeti email i lozinku
 1. Nastaviti dalje sa prijavom
 1. Korisnik je preusmjeren na pocetnu stranicu

- **Očekivani izlaz**: "Prijava uspješna."
<details>
  <summary>PRIKAŽI CIJELI KOD</summary>

```java
package UI;

import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.logging.LogEntries;
import org.openqa.selenium.logging.LogEntry;
import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class TryOut {
	public static void main(String[] args) {

        // Step 1: Set the path to the ChromeDriver executable
        System.setProperty("webdriver.chrome.driver", "C:\\131.0.6778.69 chromedriver-win32\\chromedriver-win32\\chromedriver.exe"); // Update with the actual path

        // Step 2: Initialize the WebDriver (ChromeDriver)
        ChromeOptions options = new ChromeOptions();
        options.setExperimentalOption("debuggerAddress", "localhost:9222");
        ChromeDriver driver = new ChromeDriver(options);

		driver.get("https://progici2front-62a5e06d95e8.herokuapp.com/");
		driver.manage().timeouts().implicitlyWait(Duration.ofMillis(5000));
		 driver.getTitle();
		 
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/nav/div/div[2]/a/button")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/div/div/div[3]/a[2]")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 // Let's Login
	        WebElement emailField = driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section/div/div/div[1]/div/div[1]/div/div[1]/input"));
	        
	        emailField.clear();  // Clear any pre-filled email
	        emailField.click();  // Make sure the field is focused
	        emailField.sendKeys("privatniemail");  // First part of the email
	        //emailField.sendKeys(Keys.SHIFT);  // Hold Shift for '@'
	        emailField.sendKeys("@");  // Type '@' symbol
	        emailField.sendKeys("gmail.com");  // Rest of the email
	        try { Thread.sleep(2000); } catch (InterruptedException e) { e.printStackTrace(); }
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //Lets Login
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section[2]/div/div/div[1]/div[1]/div/div/div/div/div[1]/div/div[1]/input")).sendKeys("privatnaZaporka");
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div/div[2]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
	        // Dobijanje logova iz browsera
	        LogEntries logs = driver.manage().logs().get("browser");
	        for (LogEntry entry : logs) {
	            System.out.println(entry.getMessage());
	        }
	
	
	
	}

}

```
</details>

<details>
  <summary>PRIKAŽI SLIKE</summary>

![Snimka zaslona 2025-01-17 023300](https://github.com/user-attachments/assets/318a335b-7e88-42c2-b30a-86934cb63676)

![Snimka zaslona 2025-01-17 023347](https://github.com/user-attachments/assets/99217bb8-a8df-4deb-aaba-584c244cd5fe)

![Snimka zaslona 2025-01-17 023419](https://github.com/user-attachments/assets/01481c62-b3ff-458d-8e10-0e547af6d138)

![Snimka zaslona 2025-01-17 023443](https://github.com/user-attachments/assets/bf0a5f1e-e34d-4c3f-a836-cd9971c3cec6)

![Snimka zaslona 2025-01-17 023505](https://github.com/user-attachments/assets/52049c7c-b7a2-41d5-8b79-899a45a088bb)

</details>

***

2. **Rubni uvjet – nevažeća lozinka:**

 Ulaz: Web Stranica: https://progici2front-62a5e06d95e8.herokuapp.com , 
       Email = "imeprezime@gmail.com", Lozinka = "**********".


***


- **Koraci**:
 1. Otvoriti aplikaciju na zadanoj adresi
 1. Kliknuti gumb za prijavu
 1. Odabrati prijavu preko google-a
 1. Unijeti email i lozinku
 1. Kliknuti na "Prijava".
 1. Provjeriti je li prikazana poruka o grešci.

<details>
  <summary>PRIKAŽI CIJELI KOD</summary>

```java
package UI;

import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class TryOutFalse {
	public static void main(String[] args) {

        // Step 1: Set the path to the ChromeDriver executable
        System.setProperty("webdriver.chrome.driver", "C:\\131.0.6778.69 chromedriver-win32\\chromedriver-win32\\chromedriver.exe"); // Update with the actual path

        // Step 2: Initialize the WebDriver (ChromeDriver)
        ChromeOptions options = new ChromeOptions();
        options.setExperimentalOption("debuggerAddress", "localhost:9222");
        ChromeDriver driver = new ChromeDriver(options);

		driver.get("https://progici2front-62a5e06d95e8.herokuapp.com/");
		driver.manage().timeouts().implicitlyWait(Duration.ofMillis(5000));
		 driver.getTitle();
		 
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/nav/div/div[2]/a/button")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/div/div/div[3]/a[2]")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 // Let's Login
	        WebElement emailField = driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section/div/div/div[1]/div/div[1]/div/div[1]/input"));
	        
	        emailField.clear();  // Clear any pre-filled email
	        emailField.click();  // Make sure the field is focused
	        emailField.sendKeys("tomislavk4444");  // First part of the email
	        //emailField.sendKeys(Keys.SHIFT);  // Hold Shift for '@'
	        emailField.sendKeys("@");  // Type '@' symbol
	        emailField.sendKeys("gmail.com");  // Rest of the email
	        try { Thread.sleep(2000); } catch (InterruptedException e) { e.printStackTrace(); }
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //Lets Login
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section[2]/div/div/div[1]/div[1]/div/div/div/div/div[1]/div/div[1]/input")).sendKeys("Kriva");
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div/div[2]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
	
	
	
	}

}
```
</details>

<details>
  <summary>PRIKAŽI SLIKE</summary>

![Snimka zaslona 2025-01-17 023300](https://github.com/user-attachments/assets/321b6033-fda0-4614-8a2d-ff58e50062d2)

![Snimka zaslona 2025-01-17 023347](https://github.com/user-attachments/assets/b61f49d1-01fd-4b93-9e68-4ca46fb34b6d)

![Snimka zaslona 2025-01-17 023419](https://github.com/user-attachments/assets/fe6ccb1a-b855-49fa-b269-41bd769616cb)

![Snimka zaslona 2025-01-17 024812](https://github.com/user-attachments/assets/4efd779d-0b10-48e9-9f8a-f82c4709da43)



</details>

<details>
  <summary>console</summary>

Exception in thread "main" org.openqa.selenium.NoSuchElementException: no such element: Unable to locate element: {"method":"xpath","selector":"/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div/div[2]/div/div/button/span"}
  (Session info: chrome=131.0.6778.86)
For documentation on this error, please visit: https://www.selenium.dev/documentation/webdriver/troubleshooting/errors#no-such-element-exception
Build info: version: '4.27.0', revision: 'd6e718d134'
System info: os.name: 'Windows 11', os.arch: 'amd64', os.version: '10.0', java.version: '17.0.11'
Driver info: org.openqa.selenium.chrome.ChromeDriver
Command: [893aac06ccb3a401c616da98aa91d6f4, findElement {using=xpath, value=/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div/div[2]/div/div/button/span}]
Capabilities {acceptInsecureCerts: false, browserName: chrome, browserVersion: 131.0.6778.86, chrome: {chromedriverVersion: 131.0.6778.69 (77e2244bbcda...}, fedcm:accounts: true, goog:chromeOptions: {debuggerAddress: localhost:9222}, pageLoadStrategy: normal, platformName: any, proxy: Proxy(), se:cdp: ws://localhost:9222/devtool..., se:cdpVersion: 131.0.6778.86, setWindowRect: false, strictFileInteractability: false, timeouts: {implicit: 0, pageLoad: 300000, script: 30000}, unhandledPromptBehavior: dismiss and notify, webauthn:extension:credBlob: true, webauthn:extension:largeBlob: true, webauthn:extension:minPinLength: true, webauthn:extension:prf: true, webauthn:virtualAuthenticators: true}
Session ID: 893aac06ccb3a401c616da98aa91d6f4
	at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:77)
	at java.base/jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.base/java.lang.reflect.Constructor.newInstanceWithCaller(Constructor.java:499)
	at java.base/java.lang.reflect.Constructor.newInstance(Constructor.java:480)
	at org.openqa.selenium.remote.ErrorCodec.decode(ErrorCodec.java:167)
	at org.openqa.selenium.remote.codec.w3c.W3CHttpResponseCodec.decode(W3CHttpResponseCodec.java:138)
	at org.openqa.selenium.remote.codec.w3c.W3CHttpResponseCodec.decode(W3CHttpResponseCodec.java:50)
	at org.openqa.selenium.remote.HttpCommandExecutor.execute(HttpCommandExecutor.java:190)
	at org.openqa.selenium.remote.service.DriverCommandExecutor.invokeExecute(DriverCommandExecutor.java:216)
	at org.openqa.selenium.remote.service.DriverCommandExecutor.execute(DriverCommandExecutor.java:174)
	at org.openqa.selenium.remote.RemoteWebDriver.execute(RemoteWebDriver.java:545)
	at org.openqa.selenium.remote.ElementLocation$ElementFinder$2.findElement(ElementLocation.java:165)
	at org.openqa.selenium.remote.ElementLocation.findElement(ElementLocation.java:59)
	at org.openqa.selenium.remote.RemoteWebDriver.findElement(RemoteWebDriver.java:368)
	at org.openqa.selenium.remote.RemoteWebDriver.findElement(RemoteWebDriver.java:362)
	at UI.TryOutFalse.main(TryOutFalse.java:77)



<details>
  

* **Očekivani izlaz**: "Pogrešno korisničko ime ili lozinka."

***

**3. Uređivanje profila:**

 Ulaz: Web Stranica: https://progici2front-62a5e06d95e8.herokuapp.com , 
       Email = "imeprezime@gmail.com", Lozinka = "**********".


***


- **Koraci**:
 1. Otvoriti aplikaciju na zadanoj adresi
 1. Kliknuti gumb za prijavu
 1. Odabrati prijavu preko google-a
 1. Unijeti email i lozinku
 1. Nastaviti dalje sa prijavom
 1. Korisnik je preusmjeren na pocetnu stranicu

- **Očekivani izlaz**: "Prijava uspješna."
<details>
  <summary>PRIKAŽI CIJELI KOD</summary>

```java
package UI;

import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.logging.LogEntries;
import org.openqa.selenium.logging.LogEntry;
import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class TryOut {
	public static void main(String[] args) {

        // Step 1: Set the path to the ChromeDriver executable
        System.setProperty("webdriver.chrome.driver", "C:\\131.0.6778.69 chromedriver-win32\\chromedriver-win32\\chromedriver.exe"); // Update with the actual path

        // Step 2: Initialize the WebDriver (ChromeDriver)
        ChromeOptions options = new ChromeOptions();
        options.setExperimentalOption("debuggerAddress", "localhost:9222");
        ChromeDriver driver = new ChromeDriver(options);

		driver.get("https://progici2front-62a5e06d95e8.herokuapp.com/");
		driver.manage().timeouts().implicitlyWait(Duration.ofMillis(5000));
		 driver.getTitle();
		 
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/nav/div/div[2]/a/button")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //try out Login
		 driver.findElement(By.xpath("/html/body/div/div/div/div[3]/a[2]")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 // Let's Login
	        WebElement emailField = driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section/div/div/div[1]/div/div[1]/div/div[1]/input"));
	        
	        emailField.clear();  // Clear any pre-filled email
	        emailField.click();  // Make sure the field is focused
	        emailField.sendKeys("privatniemail");  // First part of the email
	        //emailField.sendKeys(Keys.SHIFT);  // Hold Shift for '@'
	        emailField.sendKeys("@");  // Type '@' symbol
	        emailField.sendKeys("gmail.com");  // Rest of the email
	        try { Thread.sleep(2000); } catch (InterruptedException e) { e.printStackTrace(); }
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //Lets Login
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[2]/div/div/div[1]/form/span/section[2]/div/div/div[1]/div[1]/div/div/div/div/div[1]/div/div[1]/input")).sendKeys("privatnaZaporka");
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div[1]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //driver.findElement(By.xpath("/html/body/div[1]/div[1]/div[2]/c-wiz/div/div[3]/div/div/div[2]/div/div/button/span")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
	        // Dobijanje logova iz browsera
	        LogEntries logs = driver.manage().logs().get("browser");
	        for (LogEntry entry : logs) {
	            System.out.println(entry.getMessage());
	        }
	
	
	
	}

}

```
</details>

<details>
  <summary>PRIKAŽI SLIKE</summary>

![Snimka zaslona 2025-01-17 023300](https://github.com/user-attachments/assets/318a335b-7e88-42c2-b30a-86934cb63676)

![Snimka zaslona 2025-01-17 023347](https://github.com/user-attachments/assets/99217bb8-a8df-4deb-aaba-584c244cd5fe)

![Snimka zaslona 2025-01-17 023419](https://github.com/user-attachments/assets/01481c62-b3ff-458d-8e10-0e547af6d138)

![Snimka zaslona 2025-01-17 023443](https://github.com/user-attachments/assets/bf0a5f1e-e34d-4c3f-a836-cd9971c3cec6)

![Snimka zaslona 2025-01-17 023505](https://github.com/user-attachments/assets/52049c7c-b7a2-41d5-8b79-899a45a088bb)

</details>

***

**4. Sortiranje učitelja**

 Ulaz: Web Stranica: https://progici2front-62a5e06d95e8.herokuapp.com , 
       MinCijena = "10", MaxCijena = "17".


***


- **Koraci**:
 1. Otvoriti aplikaciju na zadanoj adresi
 1. Kliknuti gumb za prijavu
 1. Odabrati prijavu preko google-a
 1. Unijeti email i lozinku
 1. Nastaviti dalje sa prijavom
 1. Korisnik je preusmjeren na pocetnu stranicu

- **Očekivani izlaz**: "Prijava uspješna."
<details>
  <summary>PRIKAŽI CIJELI KOD</summary>

```java
package UI;

import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.Keys;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class Sorting {
	public static void main(String[] args) {

        // Step 1: Set the path to the ChromeDriver executable
        System.setProperty("webdriver.chrome.driver", "C:\\131.0.6778.69 chromedriver-win32\\chromedriver-win32\\chromedriver.exe"); // Update with the actual path

        // Step 2: Initialize the WebDriver (ChromeDriver)
        ChromeOptions options = new ChromeOptions();
        options.setExperimentalOption("debuggerAddress", "localhost:9222");
        ChromeDriver driver = new ChromeDriver(options);

		driver.get("https://progici2front-62a5e06d95e8.herokuapp.com/");
		driver.manage().timeouts().implicitlyWait(Duration.ofMillis(5000));
		 driver.getTitle();
		 //Try out Ucitelji
		 driver.findElement(By.xpath("/html/body/div/nav/div/div[1]/a[1]")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //Try out Filter
		 driver.findElement(By.xpath("/html/body/div/div/div[1]/div/div/button[1]")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 //Min price
		 driver.findElement(By.xpath("/html/body/div/div/div[1]/div/div[2]/label[2]/div/input[1]")).sendKeys("10");
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 // Max price
		 driver.findElement(By.xpath("/html/body/div/div/div[1]/div/div[2]/label[2]/div/input[2]")).sendKeys("17");
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
		 // Klikni izvan
		 driver.findElement(By.xpath("/html/body/div/div")).click();
		 try {
			    Thread.sleep(2000); // Wait for 2 seconds
			} catch (InterruptedException e) {
			    e.printStackTrace();
			}
	}
}
```
</details>

<details>
  <summary>PRIKAŽI SLIKE</summary>

![Snimka zaslona 2025-01-17 023300](https://github.com/user-attachments/assets/318a335b-7e88-42c2-b30a-86934cb63676)

![Snimka zaslona 2025-01-17 023347](https://github.com/user-attachments/assets/99217bb8-a8df-4deb-aaba-584c244cd5fe)

![Snimka zaslona 2025-01-17 023419](https://github.com/user-attachments/assets/01481c62-b3ff-458d-8e10-0e547af6d138)

![Snimka zaslona 2025-01-17 023443](https://github.com/user-attachments/assets/bf0a5f1e-e34d-4c3f-a836-cd9971c3cec6)

![Snimka zaslona 2025-01-17 023505](https://github.com/user-attachments/assets/52049c7c-b7a2-41d5-8b79-899a45a088bb)

</details>



**Prezentacija rezultata**

Za oba tipa ispitivanja (komponenti i sustava) potrebno je:

* Jasno dokumentirati ulaze, korake, očekivane i dobivene rezultate.

* Priložiti slike ekrana, logove ili izvješća generirana alatima (npr. JUnit ili Selenium).

* Detaljno opisati ponašanje sustava, posebno u rubnim uvjetima.

* Navesti broj otkrivenih grešaka!
