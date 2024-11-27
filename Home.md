# 1. Internal Storage
### Popis
Interní úložiště je prostor uložený na zařízení, ke kterému mají přístup pouze aplikace, které tyto soubory vytvořily. Data jsou soukromá a po odinstalaci aplikace se odstraní.

### Použití
Používá se pro ukládání citlivých dat, která nemají být dostupná jiným aplikacím.

### Základní kód
```
// Zápis dat do interního úložiště
String filename = "myfile";
String fileContents = "Hello, world!";
try (FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE)) {
    fos.write(fileContents.getBytes());
} catch (IOException e) {
    e.printStackTrace();
}

// Čtení dat z interního úložiště
try (FileInputStream fis = openFileInput(filename)) {
    int c;
    StringBuilder temp = new StringBuilder();
    while ((c = fis.read()) != -1) {
        temp.append((char) c);
    }
    String data = temp.toString();
} catch (IOException e) {
    e.printStackTrace();
}
```

# 2. External Storage
### Popis
Externí úložiště umožňuje ukládat data, která mohou být přístupná i jinými aplikacemi nebo přenositelná mezi zařízeními. Obvykle se používá pro větší soubory, které nemusí být soukromé.

### Použití
Ukládá se zde multimediální obsah, dokumenty nebo jiné velké soubory.

### Základní kód
```
// Kontrola dostupnosti externího úložiště
if (Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED)) {
    File file = new File(getExternalFilesDir(null), "myfile.txt");
    try (FileOutputStream fos = new FileOutputStream(file)) {
        fos.write("Hello, external world!".getBytes());
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

# 3. SQLite
### Popis
SQLite je vestavěná relační databáze pro ukládání strukturovaných dat. Ideální pro malé aplikace, kde je nutné ukládat komplexní datové struktury, které vyžadují dotazy SQL.

### Použití
Vhodné pro ukládání datových struktur, jako jsou seznamy nebo tabulky.

### Základní kód
```
public class MyDatabaseHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "MyDatabase.db";
    private static final int DATABASE_VERSION = 1;

    public MyDatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE my_table (id INTEGER PRIMARY KEY, name TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS my_table");
        onCreate(db);
    }
}
```

# 4. Room Database
### Popis
Room je nadstavba nad SQLite, která poskytuje objektově-orientované API a zjednodušuje práci s databází. Umožňuje používat anotace pro deklaraci entit a dotazů.

### Použití
Výhodné pro složitější aplikace, kde je potřeba použít SQL dotazy, ale s jednodušší správou databáze než přímo v SQLite.

### Základní kód
```
@Entity
public class User {
    @PrimaryKey
    public int id;
    public String name;
}

@Dao
public interface UserDao {
    @Insert
    void insert(User user);

    @Query("SELECT * FROM user WHERE id = :userId")
    User getUserById(int userId);
}

@Database(entities = {User.class}, version = 1)
public abstract class AppDatabase extends RoomDatabase {
    public abstract UserDao userDao();
}
```

# 5. Content Providers
### Popis
Content Providers umožňují sdílet data mezi aplikacemi, přičemž poskytují mechanismus pro zajištění bezpečného přístupu. Typicky se používají pro přístup k datům kontaktů, fotografií nebo souborů z jiných aplikací.

### Použití
Používá se k bezpečnému sdílení dat mezi aplikacemi.

### Základní kód
```
// Načítání kontaktů
Cursor cursor = getContentResolver().query(
        ContactsContract.Contacts.CONTENT_URI,
        null, null, null, null);
if (cursor != null) {
    while (cursor.moveToNext()) {
        String contactName = cursor.getString(cursor.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME));
        // Zpracování kontaktu
    }
    cursor.close();
}
```

# 6. DataStore
### Popis
DataStore je moderní řešení od Google pro ukládání jednoduchých dat. Podporuje dvě varianty: Preferences DataStore a Proto DataStore, přičemž Preferences je založené na klíč/hodnota párech a Proto pro ukládání strukturovaných dat.

### Použití
Preferované pro ukládání nastavení aplikace a jednoduchých dat, která nevyžadují komplexní struktury.

### Základní kód (Preferences DataStore)
```
// Inicializace DataStore
private DataStore<Preferences> dataStore = PreferenceDataStoreFactory.create(
    () -> getApplicationContext().getDataStoreFile("settings")
);

// Ukládání dat
void saveSetting(String key, String value) {
    dataStore.edit(preferences -> {
        preferences.set(stringPreferencesKey(key), value);
    });
}

// Načítání dat
Flow<String> getSetting(String key) {
    return dataStore.data().map(preferences -> preferences.get(stringPreferencesKey(key)));
}
```

# 7. Cloud-based Storage
### Popis
Cloudové úložiště umožňuje ukládání dat na vzdálené servery, což usnadňuje přístup a synchronizaci mezi zařízeními. Často se používá Firebase nebo jiné služby, které poskytují backend.

### Použití
Ideální pro sdílení dat mezi více zařízeními a synchronizaci uživatelských dat.

### Základní kód (Firebase Cloud Storage)
```
// Nahrávání souboru na Firebase Cloud Storage
FirebaseStorage storage = FirebaseStorage.getInstance();
StorageReference storageRef = storage.getReference();
StorageReference fileRef = storageRef.child("uploads/myfile.txt");

byte[] data = "Hello, Cloud!".getBytes();
fileRef.putBytes(data)
    .addOnSuccessListener(taskSnapshot -> {
        // Soubor nahrán úspěšně
    })
    .addOnFailureListener(e -> {
        // Chyba při nahrávání
    });
```