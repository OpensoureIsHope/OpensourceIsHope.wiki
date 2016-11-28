-한혜진의 Wiki Page입니다- 

2016-11-17 
1. 현재 local에 clone해 온 상태임 


# 로그인데이터베이스 추가

1. 데이터베이스 생성

데이터베이스에는 내부저장소, 외부와 연결이 가능합니다.

* 내부저장소 
안드로이드 프로젝트를 진행하다 보면 DATA를 보관하고 사용하게 되는 경우에사용
ex)회원가입을 통해 회원정보를 저장할때 

안드로이드는 SQLiteDatabase라는 DATABASE 를 제공
만약 DATA를 저장해서 사용하게 되는 경우가 생길 경우  SQLiteDatabase 와 DatabaseHelper(DB생성 및 관리를 도와줌)
-> 이를 사용해서 쓸 수 있음


***
**1. 테이블 만들기**

public class Databases {
    public static final class CreateDB implements BaseColumns {
        //public static final String _ID = "ID";
        public static final String ID = "id";
        public static final String NAME = "name";
        public static final String IMAGE = "image";
        public static final String PWD = "pwd";
        public static final String MAJOR = "major";
        public static final String GENDER = "gender";
        public static final String _TABLENAME = "memberinfo";
        // id name number time image
        public static final String _s =
                "create table "+_TABLENAME+"("
                        +_ID+" integer primary key autoincrement, "
                        +ID+" text , "
                        +PWD+" text , "
                        +NAME+" text , "
                        +MAJOR+" text , "
                        +GENDER+" text , "
                        +IMAGE+" text );";
    }
    }

**2. 데이터베이스 관리하는 DatabaseHelper 생성 **
**- 이곳에서는 테이블 삽입/삭제/수정/조회하는 메소드를 작성**

public class DbOpenHelper {
    public static final String DATABASE_NAME = "ossteam.db";
    public static final int DATABASE_VERSION = 1;
    public static SQLiteDatabase mDB;
    private DatabaseHelper mDBHelper;
    private Context mCtx;

    private ArrayList<ItemData> itemDatas = null;



    public class DatabaseHelper extends SQLiteOpenHelper {

        private SQLiteDatabase mDB;

        // 생성자
        public DatabaseHelper(Context context, String name,  CursorFactory factory, int version) {

            super(context, name, factory, version);
            getReadableDatabase();
        }

        // 최초 DB를 만들때 한번만 호출된다.
        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(Databases.CreateDB._s);
            open();
            this.mDB = mDB;

        }

        // 버전이 업데이트 되었을 경우 DB를 다시 만들어 준다.
        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            db.execSQL("DROP TABLE IF EXISTS "+ Databases.CreateDB._TABLENAME);
            onCreate(db);
        }
    }

    public DbOpenHelper(Context context){
        this.mCtx = context;
    }

    public DbOpenHelper open() throws SQLException {
        mDBHelper = new DatabaseHelper(mCtx, DATABASE_NAME, null, DATABASE_VERSION);
        mDBHelper.getWritableDatabase();
        return this;
    }


    // id name number check time image
    public void DbInsertJoin(ItemData itemDatas){
        String query = "select * from memberinfo";

        open();

        mDBHelper.getWritableDatabase();
        ContentValues values = new ContentValues();
        System.out.println("체크용용용1");

        Cursor c1 = mDB.rawQuery(query, null);
        int count = c1.getCount();
        values.put("ID", count);
        values.put("id", itemDatas.getId());
        values.put("pwd", itemDatas.getPwd());
        values.put("name", itemDatas.getName());
        values.put("major", itemDatas.getMajor());
        values.put("gender", itemDatas.getGender());
        values.put("image", itemDatas.getImg());

        System.out.println("체크용용용2");

        mDB.insert("memberinfo", null, values);
        System.out.println("체크용용용3");
        mDB.close();

    }

    /**
     * DB항목 업그레이드 - 수정할 때 사용
     * @param id
     * @param pwd
     * @param major
     * @param name
     * @param gender
     * @param img

    public void DbUpdate(String id, String pwd, String name, String major ,String gender, String img){

        ContentValues values = new ContentValues();
        values.put("name",name);
        values.put("number",number);
        values.put("time",time);
        values.put("image",img);

        mDB.update("devices", values, "_id=?", new String[]{id});

    }
*/


    /**
     * 항목 삭제하는 함수
     * @param id
     */
    public void DbDeleteJoin(String id) {

        mDB.delete("memberinfo", "_id=?", new String[]{id});

    }
//로그인을 위해 체크하는 함수
    public String DbSelectUser(String id){
        System.out.println("체크용용용4");
        open();

        String SQL = "select id, pwd from memberinfo";
        String a, b;
        b = "찾지못하였습니다.";
           mDB = mDBHelper.getReadableDatabase();
            Cursor c1 = mDB.rawQuery(SQL, null);
        System.out.println("체크용용용5");

        if (c1.moveToFirst()) {
                do {
                    a = c1.getString(0);
                    b = c1.getString(1);

                    if (a.equals(id)) {
                        b = c1.getString(1);
                        break;
                    }
                }
                while (c1.moveToNext());
            }
        System.out.println("체크용용용6");

        return b;
    }
    /**
     * devices테이블에 저장되어있는 값들을 반환하는 함수 - 리스트뷰 뿌릴 때 호출
     * @return
     */
    public void DbSelectJoin() {
        mDB = mDBHelper.getReadableDatabase();
        Cursor c = mDB.rawQuery("select * from memberinfo", null);


//        Log.i("dbtest" , "갯수 : " + String.valueOf(c.getCount()));

        int recordCount = c.getCount();
        println("cursor count : " + recordCount + "\n");
        itemDatas = new ArrayList<ItemData>();
        ItemData listViewItem = new ItemData();
        for (int i = 0; i < recordCount; i++) {
            c.moveToNext();

            String _id = c.getString(0);
            String id = c.getString(1);
            String pwd = c.getString(2);
            String name = c.getString(3);
            String major = c.getString(4);
            String gender = c.getString(5);
            println(name + id + pwd + major + gender + _id);

            listViewItem.id=id;
            listViewItem.name = name;
            listViewItem.pwd = pwd;
            listViewItem.major = major;
            listViewItem.gender = gender;

            listViewItem.name = name;
            itemDatas.add(listViewItem);
        }
        c.close();

}
    public void close(){
        mDB.close();
    }

}




**3. 데이터베이스에 있는 필드를 가져다 쓸 수 있는 itemdata 생성**

package com.semi.sopt_19th_2.Database;

/**
 * Created by hyejin on 2016-11-27.
 */
public class ItemData {

    public int ID;
    public String id;
    public String name;
    public String major;
    public String gender;

    public void setPwd(String pwd) {
        this.pwd = pwd;
    }

    public void setID(int ID) {
        this.ID = ID;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setMajor(String major) {
        this.major = major;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }

    public void setImg(String img) {
        this.img = img;
    }

    public String pwd;
    public String img;

    public String getImg() {return img;}

    public int getID() {
        return ID;
    }

    public String getId() {
        return id;
    }

    public String getMajor() {
        return major;
    }

    public String getGender() {
        return gender;
    }

    public String getPwd() {
        return pwd;
    }

    public String getName() {
        return name;
    }
}

