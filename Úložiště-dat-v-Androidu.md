# 1. Internal Storage
## Popis
Interní úložiště je prostor uložený na zařízení, ke kterému mají přístup pouze aplikace, které tyto soubory vytvořily. Data jsou soukromá a po odinstalaci aplikace se odstraní.

## Použití
Používá se pro ukládání citlivých dat, která nemají být dostupná jiným aplikacím.

## Základní kód

`hghgh
oooo`

`// Zápis dat do interního úložiště`
`String filename = "myfile";`
`String fileContents = "Hello, world!";`
`try (FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE)) {`
    `fos.write(fileContents.getBytes());`
`} catch (IOException e) {`
    `e.printStackTrace();`
`}`

`// Čtení dat z interního úložiště`
`try (FileInputStream fis = openFileInput(filename)) {`
    `int c;`
    `StringBuilder temp = new StringBuilder();`
    `while ((c = fis.read()) != -1) {`
        `temp.append((char) c);`
    `}`
    `String data = temp.toString();`
`} catch (IOException e) {`
    `e.printStackTrace();`
`}`
