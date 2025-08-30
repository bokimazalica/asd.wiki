naravno — hajde da ovo spustimo na nivo “prvi put otvaram Android Studio i želim da položim”. Dobićeš korak-po-korak uputstvo, šta da klikneš, šta da kucaš i zašto. Nakon ovoga ćeš moći da napraviš tipičan kolokvijumski zadatak: CRUD sa Room + Fragmenti, login + SharedPreferences + dozvola kamere, kao i Service + Notification + BroadcastReceiver i ContentProvider (kontakti).

Sve je u Java + Gradle Groovy (ne Kotlin). Ako negde vidiš “package com.example.masit”, možeš ostaviti ili promeniti u svoje.

0) Instalacija i prvi projekat

Instaliraj Android Studio (standardna instalacija; JDK je uključen).

Otvori → New Project → Empty Views Activity.

Name: KolokvijumApp

Language: Java

Minimum SDK: API 24 (Android 7.0)

Klikni Finish. Sačekaj da se Gradle Build završi (status bar dole).

Dodavanje zavisnosti (Room, RecyclerView…)

Otvori app/build.gradle i u dependencies dodaj (ako već nije):

implementation "androidx.appcompat:appcompat:1.7.0"
implementation "com.google.android.material:material:1.12.0"
implementation "androidx.recyclerview:recyclerview:1.3.2"
implementation "androidx.fragment:fragment:1.8.2"

implementation "androidx.room:room-runtime:2.6.1"
annotationProcessor "androidx.room:room-compiler:2.6.1"


U sekciji android { buildFeatures { viewBinding true } } uključi viewBinding (nije obavezno, ali pomaže).
Klikni Sync Now (žuto dugme gore desno).

1) Šta je šta (kratko i jasno)

Activity = ceo ekran. Primer: LoginActivity, HomeActivity.

Fragment = deo ekrana koji Activity ubacuje/menja (npr. “Studenti”, “Predmeti”, “Ocene”).

RecyclerView + Adapter = lista stavki (brzo i lakše od ListView).

Room = lokalna baza (SQLite) sa Java klasama (Entities/DAO/Database).

SharedPreferences = male “kvake” (čuvamo email/ime, ulogu…).

Permission = traženje dozvole u runtime-u (kamera, kontakti).

Service = posao u pozadini (muzika, tajmer) + Notification za prikaz.

BroadcastReceiver = sluša događaje (npr. klik na dugme u notifikaciji).

ContentProvider = čitanje podataka iz sistema ili druge app (kontakti, slike…).

2) Tvoj prvi CRUD (Room + RecyclerView + Fragment) – najvažniji deo

Cilj: napraviti jedan fragment sa listom i dodavanjem. Ako to znaš, lako dodaš još 2 fragmenta.

2.1 Napravi pakete (folderi koda)

U app/java/ desni klik na tvoj paket (npr. com.example.kolokvijumapp) → New > Package:

data.entities

data.dao

data

ui

ui.fragments

2.2 Entity (tabela)

Desni klik na data.entities → New > Java Class → Student:

package com.example.kolokvijumapp.data.entities;

import androidx.room.Entity;
import androidx.room.PrimaryKey;

@Entity
public class Student {
    @PrimaryKey(autoGenerate = true)
    public long id;

    public String ime;
    public String prezime;
    public int godina;
}


Napomena: Svaka tabela = jedna @Entity klasa sa @PrimaryKey.

2.3 DAO (upiti)

Desni klik na data.dao → New > Java Class → StudentDao:

package com.example.kolokvijumapp.data.dao;

import androidx.room.Dao;
import androidx.room.Delete;
import androidx.room.Insert;
import androidx.room.Query;

import com.example.kolokvijumapp.data.entities.Student;

import java.util.List;

@Dao
public interface StudentDao {
    @Query("SELECT * FROM Student ORDER BY prezime, ime")
    List<Student> getAll();

    @Query("SELECT * FROM Student WHERE ime LIKE '%' || :q || '%' OR prezime LIKE '%' || :q || '%'")
    List<Student> search(String q);

    @Insert
    long insert(Student s);

    @Delete
    void delete(Student s);
}

2.4 Baza

Desni klik na data → New > Java Class → AppDatabase:

package com.example.kolokvijumapp.data;

import android.content.Context;
import androidx.room.Database;
import androidx.room.Room;
import androidx.room.RoomDatabase;

import com.example.kolokvijumapp.data.dao.StudentDao;
import com.example.kolokvijumapp.data.entities.Student;

@Database(entities = {Student.class}, version = 1)
public abstract class AppDatabase extends RoomDatabase {
    private static volatile AppDatabase INSTANCE;
    public abstract StudentDao studentDao();

    public static AppDatabase get(Context ctx) {
        if (INSTANCE == null) {
            synchronized (AppDatabase.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(
                            ctx.getApplicationContext(),
                            AppDatabase.class,
                            "appdb.db"
                    )
                    .allowMainThreadQueries() // OK za kolokvijum
                    .build();
                }
            }
        }
        return INSTANCE;
    }
}

2.5 XML layout za fragment i stavku liste

Otvori res/layout → desni klik → New > Layout Resource File:

fragment_studenti.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:padding="12dp"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent" android:layout_height="wrap_content">
        <ImageButton
            android:id="@+id/btnNew"
            android:src="@android:drawable/ic_menu_add"
            android:contentDescription="New"/>
        <EditText
            android:id="@+id/etQ"
            android:hint="Pretraga"
            android:layout_width="0dp" android:layout_height="wrap_content"
            android:layout_weight="1"/>
        <ImageButton
            android:id="@+id/btnSearch"
            android:src="@android:drawable/ic_menu_search"
            android:contentDescription="Search"/>
    </LinearLayout>

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rv"
        android:layout_width="match_parent" android:layout_height="match_parent"/>
</LinearLayout>


item_student.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal" android:padding="8dp"
    android:layout_width="match_parent" android:layout_height="wrap_content">

    <TextView
        android:id="@+id/tvLine1"
        android:textStyle="bold"
        android:layout_width="0dp" android:layout_height="wrap_content"
        android:layout_weight="1"/>

    <ImageButton
        android:id="@+id/btnDelete"
        android:src="@android:drawable/ic_menu_delete"
        android:contentDescription="Delete"/>
</LinearLayout>

2.6 Fragment sa RecyclerView + Adapter

Desni klik na ui.fragments → New > Java Class → StudentiFragment:

package com.example.kolokvijumapp.ui.fragments;

import android.app.AlertDialog;
import android.os.Bundle;
import android.view.*;
import android.widget.*;
import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.fragment.app.Fragment;
import androidx.recyclerview.widget.*;

import com.example.kolokvijumapp.R;
import com.example.kolokvijumapp.data.AppDatabase;
import com.example.kolokvijumapp.data.entities.Student;

import java.util.ArrayList;
import java.util.List;

public class StudentiFragment extends Fragment {
    private RecyclerView rv; private Adapter ad; private EditText etQ;

    @Nullable @Override
    public View onCreateView(@NonNull LayoutInflater inf, @Nullable ViewGroup c, @Nullable Bundle b){
        View v = inf.inflate(R.layout.fragment_studenti, c, false);
        rv = v.findViewById(R.id.rv);
        etQ = v.findViewById(R.id.etQ);
        ImageButton btnNew = v.findViewById(R.id.btnNew);
        ImageButton btnSearch = v.findViewById(R.id.btnSearch);

        rv.setLayoutManager(new LinearLayoutManager(getContext()));
        ad = new Adapter(); rv.setAdapter(ad);

        btnNew.setOnClickListener(x -> showAddDialog());
        btnSearch.setOnClickListener(x -> {
            String q = etQ.getText().toString().trim();
            List<Student> res = AppDatabase.get(requireContext()).studentDao().search(q);
            ad.setData(res);
        });

        refresh();
        return v;
    }

    private void refresh(){
        List<Student> all = AppDatabase.get(requireContext()).studentDao().getAll();
        ad.setData(all);
    }

    private void showAddDialog(){
        View dlg = LayoutInflater.from(getContext()).inflate(R.layout.dialog_add_student, null);
        EditText etIme = dlg.findViewById(R.id.etIme);
        EditText etPrez = dlg.findViewById(R.id.etPrezime);
        EditText etGod = dlg.findViewById(R.id.etGodina);

        new AlertDialog.Builder(getContext())
            .setTitle("Novi student")
            .setView(dlg)
            .setPositiveButton("Sačuvaj", (d,w)->{
                Student s = new Student();
                s.ime = etIme.getText().toString().trim();
                s.prezime = etPrez.getText().toString().trim();
                try { s.godina = Integer.parseInt(etGod.getText().toString().trim()); } catch (Exception e) { s.godina = 1; }
                AppDatabase.get(requireContext()).studentDao().insert(s);
                refresh();
            })
            .setNegativeButton("Otkaži", null)
            .show();
    }

    // Adapter
    private class Adapter extends RecyclerView.Adapter<VH>{
        List<Student> data = new ArrayList<>();
        void setData(List<Student> d){ data = d; notifyDataSetChanged(); }

        @NonNull @Override public VH onCreateViewHolder(@NonNull ViewGroup p, int vt){
            return new VH(LayoutInflater.from(p.getContext()).inflate(R.layout.item_student, p, false));
        }
        @Override public void onBindViewHolder(@NonNull VH h, int i){
            Student s = data.get(i);
            h.t1.setText(s.ime + " " + s.prezime + " (god: " + s.godina + ")");
            h.del.setOnClickListener(v -> {
                Student tmp = new Student(); tmp.id = s.id;
                AppDatabase.get(requireContext()).studentDao().delete(tmp);
                refresh();
            });
        }
        @Override public int getItemCount(){ return data.size(); }
    }

    private static class VH extends RecyclerView.ViewHolder{
        TextView t1; ImageButton del;
        VH(View v){ super(v); t1 = v.findViewById(R.id.tvLine1); del = v.findViewById(R.id.btnDelete); }
    }
}


Napravimo layout za dijalog: dialog_add_student.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:padding="12dp"
    android:layout_width="match_parent" android:layout_height="wrap_content">
    <EditText android:id="@+id/etIme" android:hint="Ime"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>
    <EditText android:id="@+id/etPrezime" android:hint="Prezime"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>
    <EditText android:id="@+id/etGodina" android:hint="Godina" android:inputType="number"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>
</LinearLayout>

2.7 Activity koji menja fragmente (3 taba)

Napravi activity_main.xml s toolbarom (3 dugmeta) + container:

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:layout_width="match_parent" android:layout_height="match_parent">

    <LinearLayout
        android:orientation="horizontal" android:padding="8dp"
        android:layout_width="match_parent" android:layout_height="wrap_content">
        <ImageButton android:id="@+id/btnTab1" android:src="@android:drawable/ic_menu_agenda"/>
        <ImageButton android:id="@+id/btnTab2" android:src="@android:drawable/ic_menu_edit"/>
        <ImageButton android:id="@+id/btnTab3" android:src="@android:drawable/ic_menu_search"/>
    </LinearLayout>

    <FrameLayout
        android:id="@+id/fragmentContainer"
        android:layout_width="match_parent" android:layout_height="0dp"
        android:layout_weight="1"/>
</LinearLayout>


MainActivity.java:

package com.example.kolokvijumapp.ui;

import android.os.Bundle;
import android.widget.ImageButton;
import androidx.appcompat.app.AppCompatActivity;
import com.example.kolokvijumapp.R;
import com.example.kolokvijumapp.ui.fragments.StudentiFragment;

public class MainActivity extends AppCompatActivity {

    private void show(androidx.fragment.app.Fragment f){
        getSupportFragmentManager().beginTransaction()
            .replace(R.id.fragmentContainer, f)
            .commit();
    }

    @Override protected void onCreate(Bundle b){
        super.onCreate(b);
        setContentView(R.layout.activity_main);

        ImageButton t1 = findViewById(R.id.btnTab1);
        ImageButton t2 = findViewById(R.id.btnTab2);
        ImageButton t3 = findViewById(R.id.btnTab3);

        t1.setOnClickListener(v -> show(new StudentiFragment()));
        // t2 i t3 isto kada dodaš jos 2 fragmenta (PredmetiFragment, OceneFragment)

        show(new StudentiFragment()); // podrazumevano
    }
}


Manifest: u <application> dodaj aktivnost (ako nije već tu):

<activity android:name=".ui.MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>


➡️ Pokreni na emulatoru. Ako vidiš listu i možeš da dodaš/brišeš, pobedio si CRUD deo.
Kasnije samo kopiraš StudentiFragment u PredmetiFragment i OceneFragment i prilagodiš polja/DAO.

3) Login + SharedPreferences + dozvola kamere
3.1 LoginActivity (kao prvi ekran)

activity_login.xml (email, lozinka, ime + dugme):

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:padding="24dp"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <EditText android:id="@+id/etEmail" android:hint="Email" android:inputType="textEmailAddress"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>

    <EditText android:id="@+id/etPass" android:hint="Lozinka" android:inputType="textPassword"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>

    <EditText android:id="@+id/etName" android:hint="Vaše ime"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>

    <Button android:id="@+id/btnLogin" android:text="Prijava"
        android:layout_width="match_parent" android:layout_height="wrap_content"/>
</LinearLayout>


LoginActivity.java:

package com.example.kolokvijumapp.ui;

import android.content.*;
import android.os.Bundle;
import android.text.TextUtils;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;
import com.example.kolokvijumapp.R;

public class LoginActivity extends AppCompatActivity {
    @Override protected void onCreate(Bundle b){
        super.onCreate(b);
        setContentView(R.layout.activity_login);

        EditText etEmail = findViewById(R.id.etEmail);
        EditText etPass  = findViewById(R.id.etPass);
        EditText etName  = findViewById(R.id.etName);
        Button btn       = findViewById(R.id.btnLogin);

        btn.setOnClickListener(v -> {
            String email = etEmail.getText().toString().trim();
            String pass  = etPass.getText().toString().trim();
            String name  = etName.getText().toString().trim();
            if (TextUtils.isEmpty(email) || TextUtils.isEmpty(pass) || TextUtils.isEmpty(name)) {
                Toast.makeText(this, "Popuni sva polja", Toast.LENGTH_SHORT).show();
                return;
            }
            SharedPreferences sp = getSharedPreferences("prefs", MODE_PRIVATE);
            sp.edit().putString("email", email).putString("name", name).apply();

            startActivity(new Intent(this, HomeActivity.class));
            finish();
        });
    }
}


Manifest – postavi Login kao LAUNCHER, a MainActivity ostavi bez intent-filtera ili ga otvaraj iz HomeActivity:

<activity android:name=".ui.HomeActivity"/>
<activity android:name=".ui.MainActivity"/>

<activity android:name=".ui.LoginActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>

3.2 HomeActivity (2 dugmeta: kamera → lista ulogovanih; crvena pozadina + ime)

activity_home.xml (3 dugmeta + TextView za status):

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:padding="24dp"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <Button android:id="@+id/btnCameraUsers" android:text="Kamera -> Lista ulogovanih"/>
    <Button android:id="@+id/btnRedAndName" android:text="Crvena pozadina + ime"/>
    <Button android:id="@+id/btnOpenMain" android:text="Otvori glavni (3 taba)"/>

    <TextView android:id="@+id/tvStatus" android:paddingTop="16dp"/>
</LinearLayout>


HomeActivity.java (dozvola + ime):

package com.example.kolokvijumapp.ui;

import android.Manifest;
import android.content.*;
import android.content.pm.PackageManager;
import android.graphics.Color;
import android.os.Bundle;
import android.widget.*;
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;
import com.example.kolokvijumapp.R;

public class HomeActivity extends AppCompatActivity {
    private TextView tv;

    private final ActivityResultLauncher<String> askCamera =
            registerForActivityResult(new ActivityResultContracts.RequestPermission(), granted -> {
                if (granted) {
                    startActivity(new Intent(this, UserListActivity.class));
                } else {
                    tv.setText("Nije dozvoljena kamera!");
                }
            });

    @Override protected void onCreate(Bundle b){
        super.onCreate(b);
        setContentView(R.layout.activity_home);

        Button cam = findViewById(R.id.btnCameraUsers);
        Button red = findViewById(R.id.btnRedAndName);
        Button open = findViewById(R.id.btnOpenMain);
        tv = findViewById(R.id.tvStatus);

        cam.setOnClickListener(v -> {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED) {
                startActivity(new Intent(this, UserListActivity.class));
            } else {
                askCamera.launch(Manifest.permission.CAMERA);
            }
        });

        red.setOnClickListener(v -> {
            v.getRootView().setBackgroundColor(Color.RED);
            SharedPreferences sp = getSharedPreferences("prefs", MODE_PRIVATE);
            String name = sp.getString("name", "(nepoznat)");
            tv.setText("Ulogovani: " + name);
        });

        open.setOnClickListener(v -> startActivity(new Intent(this, MainActivity.class)));
    }
}


Manifest dodaj dozvolu:

<uses-permission android:name="android.permission.CAMERA"/>


UserListActivity prikaže ko se logovao (možeš da vodiš tabelu u bazi ili jednostavno da prikažeš samo trenutnog – za kolokvijum često traže tabelu logovanja; mi je već imamo u prethodnom kodu koji sam ti slao; možeš je kopirati ako treba).

4) Service + Notification + BroadcastReceiver (kratka, radna varijanta)
4.1 Resurs: dodaj ton

Desni klik na res → New > Android Resource Directory → Resource type: raw → OK.
U res/raw/ ubaci mali melody.mp3.

4.2 Konstante (opciono)

Const.java:

public class Const {
    public static final String CH_ID = "music_channel";
    public static final String ACTION_ISPISI = "com.example.ACTION_ISPISI";
}

4.3 Service

svc/MusicService.java:

public class MusicService extends Service {
    MediaPlayer mp;

    @Override public void onCreate() {
        super.onCreate();
        if (android.os.Build.VERSION.SDK_INT >= 26) {
            NotificationChannel ch = new NotificationChannel(Const.CH_ID, "Music", NotificationManager.IMPORTANCE_LOW);
            ((NotificationManager)getSystemService(NOTIFICATION_SERVICE)).createNotificationChannel(ch);
        }
    }

    @Override public int onStartCommand(Intent i, int f, int id) {
        if (mp == null) { mp = MediaPlayer.create(this, R.raw.melody); mp.setLooping(true); }
        if (!mp.isPlaying()) mp.start();

        Intent act = new Intent(Const.ACTION_ISPISI);
        PendingIntent pi = PendingIntent.getBroadcast(this, 0, act,
                PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        Notification n = new NotificationCompat.Builder(this, Const.CH_ID)
                .setSmallIcon(R.drawable.ic_launcher_foreground)
                .setContentTitle("Melodija")
                .setContentText("Servis radi")
                .addAction(0, "Ispiši", pi)
                .build();

        startForeground(1, n);
        return START_STICKY;
    }

    @Override public void onDestroy() { if (mp!=null){ mp.stop(); mp.release(); mp=null; } }
    @Override public IBinder onBind(Intent intent) { return null; }
}

4.4 BroadcastReceiver

svc/NotificationReceiver.java:

public class NotificationReceiver extends BroadcastReceiver {
    @Override public void onReceive(Context c, Intent i) {
        if (Const.ACTION_ISPISI.equals(i.getAction())) {
            Log.i("Kolokvijum", "Pozdrav iz servisa!");
        }
    }
}

4.5 Manifest upisi

U <application>:

<service android:name=".svc.MusicService" android:exported="false"/>
<receiver android:name=".svc.NotificationReceiver" android:exported="true">
    <intent-filter>
        <action android:name="com.example.ACTION_ISPISI"/>
    </intent-filter>
</receiver>

4.6 Dugme u Activity za start
startService(new Intent(this, MusicService.class));


To je to: servis krene, pusti ton, prikaže notifikaciju sa akcijom “Ispiši” koja piše u Logcat.

5) ContentProvider (čitanje kontakata)
5.1 Dozvola + runtime

Manifest:

<uses-permission android:name="android.permission.READ_CONTACTS"/>


Runtime u Activity:

if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_CONTACTS)
        == PackageManager.PERMISSION_GRANTED) {
    loadContacts();
} else {
    requestPermissions(new String[]{Manifest.permission.READ_CONTACTS}, 200);
}

5.2 Učitavanje i prikaz u ListView
private void loadContacts() {
    Cursor cur = getContentResolver().query(
        ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
        new String[]{
            ContactsContract.CommonDataKinds.Phone.DISPLAY_NAME,
            ContactsContract.CommonDataKinds.Phone.NUMBER
        }, null, null,
        ContactsContract.CommonDataKinds.Phone.DISPLAY_NAME + " ASC"
    );
    List<String> list = new ArrayList<>();
    if (cur != null) {
        while (cur.moveToNext()) {
            list.add(cur.getString(0) + " — " + cur.getString(1));
        }
        cur.close();
    }
    ListView lv = findViewById(R.id.lv);
    lv.setAdapter(new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, list));
}


Layout (npr. activity_contacts.xml):

<ListView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/lv"
    android:layout_width="match_parent" android:layout_height="match_parent"/>

6) Najčešće greške i kako da ih rešiš

Gradle Sync failed → proveri internet, zatim File > Sync Project with Gradle Files.

ClassNotFound/InflateException → layout referencira klasu koja ne postoji ili je pogrešan package. Proveri package na vrhu .java.

RecyclerView prazan → zaboravljen setLayoutManager ili setAdapter ili lista je prazna.

Room insert puca → verovatno nema @PrimaryKey(autoGenerate = true).

Resource not found (R.raw.melody) → fajl nije u res/raw/ ili ime sadrži velika slova/razmake.

Permission denied → dodaj i u Manifest i traži runtime permission.

JOIN/DTO ne puni polje → koristi AS alias u SQL-u i isto ime polja u DTO klasi.

7) Taktika za kolokvijum (redosled rada)

Nacrtaj entitete i relacije (na papiru).

Napravi Entity → DAO → AppDatabase.

Napravi jedan fragment sa listom + “New” dijalog → testiraj.

Iskopiraj za druga 2 fragmenta (samo prilagodi nazive/polja).

Napravi Activity sa 3 dugmeta za zamenu fragmenta.

Ako se traži login/permissions → dodaj LoginActivity + HomeActivity sa 2 dugmeta (kamera, crvena+ime).

Ako se traži service/notification ili content provider → dodaj prema šablonu iznad.

Ne gubi vreme na dizajn. Radi minimalno funkcionalno.

8) Mini-checklist pre predaje

 Pokreće se (bez crvenih grešaka).

 Baza radi: mogu da dodam i obrišem stavku, lista se osvežava.

 Pretraga radi (ako se traži).

 Toolbar menja fragmente.

 Login upisuje ime i posle se vidi (SharedPreferences).

 Dozvola kamere traži/poruka se ispisuje.

 (Ako treba) Service + notifikacija + receiver rade.

 (Ako treba) Kontakti se učitavaju kada odobriš READ_CONTACTS.

Ako želiš, mogu ovo da izvezem i kao PDF “skriptu za prvi put” (sa slikama koraka ne mogu ovde, ali tekstualno sve komande i kod su spremni). Samo reci i dobićeš fajl za fleš
