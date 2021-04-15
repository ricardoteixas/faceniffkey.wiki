```java
package net.ponury.faceniff;

import android.app.Activity;
import android.app.ProgressDialog;
import android.content.ComponentName;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.content.ServiceConnection;
import android.content.SharedPreferences;
import android.content.pm.PackageManager;
import android.content.res.Configuration;
import android.net.Uri;
import android.net.wifi.WifiManager;
import android.os.Bundle;
import android.os.Environment;
import android.os.Handler;
import android.os.IBinder;
import android.os.Message;
import android.os.PowerManager;
import android.os.ResultReceiver;
import android.preference.PreferenceManager;
import android.util.Log;
import android.view.ContextMenu;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.widget.AdapterView;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.ListView;
import android.widget.RelativeLayout;
import android.widget.Toast;
import android.widget.ToggleButton;
import com.google.ads.AdRequest;
import com.google.ads.AdSize;
import com.google.ads.AdView;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.util.concurrent.TimeoutException;
import net.ponury.faceniff.FNService;
import p000me.paranoid.jniexec.JNIExec;

/* renamed from: net.ponury.faceniff.faceniff */
public class C0132faceniff extends Activity {
    /* access modifiers changed from: private */

    /* renamed from: C */
    public static Context f438C;
    public static String data_dir = "/data/data/net.ponury.faceniff";
    public static SharedPreferences prefs;
    /* access modifiers changed from: private */
    public FNService FNS;
    private ServiceConnection FNSConn = new ServiceConnection() {
        public void onServiceDisconnected(ComponentName arg0) {
            C0132faceniff.this.FNS = null;
        }

        public void onServiceConnected(ComponentName arg0, IBinder binder) {
            Log.d("FaceNiff", "binder = " + binder);
            C0132faceniff.this.FNS = ((FNService.FNBinder) binder).getFNService(C0132faceniff.this.receiver);
            C0132faceniff.this.service_running = C0132faceniff.this.FNS.running;
            C0132faceniff.this.check_binary();
            C0132faceniff.this.set_controls();
        }
    };
    /* access modifiers changed from: private */
    public FNWorker FNW;
    private AdView adView = null;
    private Button b_menu;
    private ToggleButton b_start;
    private RelativeLayout controls;
    private SharedPreferences fn_preferences;
    /* access modifiers changed from: private */
    public final Handler handler = new Handler() {
        public void handleMessage(Message msg) {
            if (msg == null) {
                C0132faceniff.this.set_controls();
                if (C0132faceniff.this.service_running) {
                    Toast.makeText(C0132faceniff.f438C, "FaceNiff Service started", 0).show();
                } else {
                    Toast.makeText(C0132faceniff.f438C, "FaceNiff Service stopped", 0).show();
                }
                if (C0132faceniff.this.FNS.error != null) {
                    new FNAlert(C0132faceniff.f438C, C0132faceniff.this.FNS.error.equals("Service Stopped") ? "Info" : "Service Error", C0132faceniff.this.FNS.error);
                    return;
                }
                return;
            }
            String woot = msg.getData().getString("woot");
            if (woot.equals("new_session")) {
                String s = msg.getData().getString("uid");
                Log.d("FaceNiff", "session uid=[" + msg.getData().getString("uid") + "]");
                synchronized (C0132faceniff.this.FNW.f430q) {
                    C0132faceniff.this.FNW.f430q.add(s);
                    C0132faceniff.this.FNW.f430q.notifyAll();
                }
            } else if (woot.equals("possible_session")) {
                Toast.makeText(C0132faceniff.f438C, "Session found: " + msg.getData().getString("user") + " - application locked - not fetching", 0).show();
            } else if (woot.equals("updated_session")) {
                synchronized (C0132faceniff.this.FNW.adapter) {
                    C0132faceniff.this.FNW.adapter.setIP(msg.getData().getString("who"), msg.getData().getString("ip"));
                    C0132faceniff.this.FNW.adapter.setHW(msg.getData().getString("who"), msg.getData().getString("hw"));
                }
                C0132faceniff.this.FNW.adapter.notifyDataSetChanged();
            } else if (woot.equals("credentials")) {
                synchronized (C0132faceniff.this.FNW.adapter) {
                    String ip = msg.getData().getString("ip");
                    String hw = msg.getData().getString("hw");
                    String service = msg.getData().getString("service");
                    String what = msg.getData().getString("what");
                    if (C0132faceniff.this.FNW.adapter.add_credentials(ip, hw, service, what)) {
                        Toast.makeText(C0132faceniff.f438C, "Found credentials: " + ip + "@" + service + " = " + what.replace(";", "   "), 0).show();
                    }
                }
                C0132faceniff.this.FNW.adapter.notifyDataSetChanged();
            } else {
                new FNAlert(C0132faceniff.f438C, "WTF?", "unknown handler message?!");
            }
        }
    };
    private LinearLayout ll_ad = null;
    private ListView lv_profiles;
    /* access modifiers changed from: private */

    /* renamed from: pd */
    public ProgressDialog f439pd = null;
    public boolean preference;
    /* access modifiers changed from: private */
    public Handler progressH = new Handler() {
        public void handleMessage(Message msg) {
            Log.d("FaceNiff", "HM.WHAT = " + msg.what);
            switch (msg.what) {
                case 0:
                    C0132faceniff.this.f439pd = ProgressDialog.show(C0132faceniff.f438C, "Shutting down", "Please wait...", true, false);
                    return;
                case 1:
                    if (C0132faceniff.this.f439pd != null && C0132faceniff.this.f439pd.isShowing()) {
                        C0132faceniff.this.f439pd.dismiss();
                        return;
                    }
                    return;
                default:
                    return;
            }
        }
    };
    ResultReceiver receiver = new ResultReceiver(this.handler) {
        /* access modifiers changed from: protected */
        public void onReceiveResult(int resultCode, Bundle resultData) {
            Log.d("FaceNiff", "ResultReceiver: " + resultCode);
            if (resultCode == 0) {
                C0132faceniff.this.service_running = false;
            } else if (resultCode == 1) {
                C0132faceniff.this.service_running = true;
            } else if (resultCode > 5) {
                Message msg = new Message();
                msg.setData(resultData);
                C0132faceniff.this.handler.handleMessage(msg);
                return;
            }
            C0132faceniff.this.handler.handleMessage((Message) null);
        }
    };
    /* access modifiers changed from: private */
    public boolean service_running = false;
    /* access modifiers changed from: private */
    public ToggleButton tb_online;
    /* access modifiers changed from: private */
    public ToggleButton tb_sslstrip;
    /* access modifiers changed from: private */
    public ToggleButton tb_stealth;
    public boolean unlocked = false;
    /* access modifiers changed from: private */
    public boolean verbose = false;
    private final String version = "2.1";

    /* renamed from: wl */
    private PowerManager.WakeLock f440wl;

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(C0128R.layout.main);
        Log.d("FaceNiff", "onCreate");
        setup_gui();
        initialize();
        this.FNW.mo477go();
    }

    private void setup_gui() {
        f438C = this;
        this.controls = (RelativeLayout) findViewById(C0128R.C0129id.controls);
        this.tb_online = (ToggleButton) findViewById(C0128R.C0129id.tb_online);
        this.tb_stealth = (ToggleButton) findViewById(C0128R.C0129id.tb_stealth);
        this.tb_sslstrip = (ToggleButton) findViewById(C0128R.C0129id.tb_sslstrip);
        this.b_start = (ToggleButton) findViewById(C0128R.C0129id.b_start);
        this.lv_profiles = (ListView) findViewById(C0128R.C0129id.lv_profiles);
        this.b_start.setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                if (C0132faceniff.this.service_running) {
                    C0132faceniff.this.tb_online.setEnabled(true);
                    C0132faceniff.this.tb_stealth.setEnabled(true);
                    C0132faceniff.this.tb_sslstrip.setEnabled(true);
                    new service_stop_worker(C0132faceniff.this, (service_stop_worker) null).start();
                    C0132faceniff.this.verbose = false;
                } else if (!C0132faceniff.this.unlocked) {
                    new FNAlert(C0132faceniff.f438C, "Info", "This is a free and locked version of the app, it is limited to 3 facebook profiles and does not have any additional features.", "OK", new DialogInterface.OnClickListener() {
                        public void onClick(DialogInterface arg0, int arg1) {
                            C0132faceniff.this.click();
                        }
                    }, (DialogInterface.OnDismissListener) null);
                } else {
                    C0132faceniff.this.click();
                }
            }
        });
        this.b_start.setOnLongClickListener(new View.OnLongClickListener() {
            public boolean onLongClick(View arg0) {
                C0132faceniff.this.verbose = true;
                arg0.performClick();
                return true;
            }
        });
        this.tb_stealth.setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                if (((ToggleButton) arg0).isChecked()) {
                    new FNAlert(C0132faceniff.f438C, "Info", "Stealth mode is much slower than normal mode, it can take a few minutes until first profiles appear. Use it only if normal mode doesn't show any profiles!");
                }
            }
        });
        this.tb_sslstrip.setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                if (!C0132faceniff.this.unlocked) {
                    new FNAlert(C0132faceniff.f438C, "Nope", "SSLStrip is available only in full version.");
                    C0132faceniff.this.tb_sslstrip.setChecked(false);
                }
            }
        });
        if (this.FNW == null) {
            this.FNW = new FNWorker(this);
        }
        this.lv_profiles.setAdapter(this.FNW.adapter);
        this.lv_profiles.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            public void onItemClick(AdapterView<?> adapterView, View arg1, int arg2, long arg3) {
                if (!C0132faceniff.this.service_running) {
                    new FNAlert(C0132faceniff.f438C, "Error", "You must press the \"START\" button first to browse profiles");
                    return;
                }
                String uid = C0132faceniff.this.FNW.adapter.getUid(arg2);
                String host = C0132faceniff.this.FNW.adapter.getHost(arg2);
                if (!uid.equals("not available")) {
                    Log.d("FaceNiff", "Launching: " + host + "@" + uid);
                    Intent intent = new Intent("android.intent.action.VIEW");
                    intent.setData(Uri.parse("http://" + host + ":8080/" + host + "@" + uid));
                    C0132faceniff.this.startActivity(intent);
                }
            }
        });
        registerForContextMenu(this.lv_profiles);
        this.ll_ad = (LinearLayout) findViewById(C0128R.C0129id.ll_ad);
        this.b_menu = (Button) findViewById(C0128R.C0129id.menu_button);
        this.b_menu.setOnClickListener(new View.OnClickListener() {
            public void onClick(View v) {
                C0132faceniff.this.openOptionsMenu();
            }
        });
    }

    public void onDestroy() {
        Log.d("FaceNiff", "onDestroy()");
        if (!this.service_running) {
            stopService(true);
        }
        if (this.FNW != null) {
            this.FNW.join();
        }
        Log.d("FaceNiff", "workers joined");
        if (this.adView != null) {
            this.adView.destroy();
        }
        super.onDestroy();
    }

    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
        Log.d("FaceNiff", "onConfigurationChanged()");
        setup_gui();
    }

    public void onResume() {
        super.onResume();
        this.f440wl.acquire();
        Log.d("FaceNiff", "onResume");
        bindService();
    }

    public void onPause() {
        if (!this.service_running) {
            stopService(true);
        }
        unbindService(this.FNSConn);
        this.f440wl.release();
        super.onPause();
    }

    public boolean onCreateOptionsMenu(Menu menu) {
        menu.add(0, 0, 0, "Unlock app").setIcon(C0128R.drawable.ic_lock_lock);
        menu.add(0, 3, 0, "Request new key").setIcon(C0128R.drawable.ic_menu_login);
        menu.add(0, 2, 0, "Go to website").setIcon(C0128R.drawable.ic_menu_goto);
        menu.add(1, 4, 1, "Export sessions").setIcon(C0128R.drawable.ic_menu_save);
        menu.add(1, 5, 2, "Import sessions").setIcon(C0128R.drawable.ic_menu_upload);
        menu.add(1, 1, 3, "Settings").setIcon(C0128R.drawable.ic_menu_preferences);
        return true;
    }

    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case 0:
                if (this.unlocked) {
                    new FNAlert(f438C, "Unlocked", "Your app is unlocked!");
                    break;
                } else {
                    new BuyMe(f438C).show();
                    break;
                }
            case 1:
                startActivity(new Intent(getBaseContext(), FNPreferences.class));
                break;
            case 2:
                Intent intent = new Intent("android.intent.action.VIEW");
                intent.setData(Uri.parse("http://faceniff.ponury.net/"));
                startActivity(intent);
                break;
            case 3:
                new RequestNewKey(f438C).show();
                new FNAlert(f438C, "Request new key", "If you previously bought FaceNiff using PayPal, here you can request a new key for this release");
                break;
            case 4:
                flip_sessions(true);
                break;
            case 5:
                flip_sessions(false);
                break;
        }
        return true;
    }

    public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo menuInfo) {
        super.onCreateContextMenu(menu, v, menuInfo);
        menu.add(0, 0, 0, "Delete entry");
    }

    public boolean onContextItemSelected(MenuItem item) {
        int position = ((AdapterView.AdapterContextMenuInfo) item.getMenuInfo()).position;
        new File(String.valueOf(data_dir) + "/sessions/" + this.FNW.adapter.getHost(position) + "@" + this.FNW.adapter.getUid(position)).delete();
        synchronized (this.FNW.adapter) {
            this.FNW.adapter.delete(position);
            this.FNW.adapter.notifyDataSetChanged();
        }
        return true;
    }

    private void bindService() {
        Log.d("FaceNiff", "bindService");
        Intent I = new Intent(this, FNService.class);
        startService(I);
        bindService(I, this.FNSConn, 1);
    }

    /* access modifiers changed from: private */
    public void click() {
        this.tb_online.setEnabled(false);
        this.tb_stealth.setEnabled(false);
        this.tb_sslstrip.setEnabled(false);
        new Intent().setClass(this, FNService.class);
        startService();
    }

    private void startService() {
        if (this.verbose) {
            Toast.makeText(f438C, "DEBUG MODE ON", 0).show();
        }
        this.FNS.fn_start(this.tb_online.isChecked(), this.tb_stealth.isChecked(), this.tb_sslstrip.isChecked(), this.unlocked, this.verbose);
        this.verbose = false;
    }

    /* access modifiers changed from: private */
    public void stopService(boolean stop_service) {
        if (this.FNS != null) {
            this.FNS.fn_stop();
        }
        if (stop_service) {
            stopService(new Intent(this, FNService.class));
        }
    }

    /* access modifiers changed from: package-private */
    public void set_controls() {
        this.b_start.setClickable(true);
        this.tb_online.setClickable(true);
        this.tb_stealth.setClickable(true);
        this.tb_sslstrip.setClickable(true);
        if (this.service_running) {
            this.tb_online.setEnabled(false);
            this.tb_stealth.setEnabled(false);
            this.tb_sslstrip.setEnabled(false);
            this.b_start.setChecked(true);
            this.tb_online.setChecked(this.FNS.online);
            this.tb_stealth.setChecked(this.FNS.stealth);
            this.tb_sslstrip.setChecked(this.FNS.sslstrip);
            return;
        }
        this.tb_online.setEnabled(true);
        this.tb_stealth.setEnabled(true);
        this.tb_sslstrip.setEnabled(true);
        this.controls.setVisibility(0);
        this.b_start.setChecked(false);
    }

    /* access modifiers changed from: package-private */
    public void initialize() {
        this.fn_preferences = getSharedPreferences("FaceNiffPrefs", 0);
        prefs = PreferenceManager.getDefaultSharedPreferences(getBaseContext());
        if (this.fn_preferences.getBoolean("first_run", true)) {
            new FNAlert(f438C, "Disclaimer", "This program is released \"as-is\" - without any warranty, responsibility or liability. I do not take any responsibility for anything you do using this application. Using (or even keeping) this app might be illegal in your country. Use at your own risk!");
            SharedPreferences.Editor edit = this.fn_preferences.edit();
            edit.putBoolean("first_run", false);
            edit.commit();
        }
        try {
            data_dir = getPackageManager().getApplicationInfo(getPackageName(), 0).dataDir;
        } catch (PackageManager.NameNotFoundException e1) {
            e1.printStackTrace();
        }
        check_binary();
        if (test_unlock(f438C)) {
            this.unlocked = true;
            Log.i("FaceNiff", "App unlocked");
        } else {
            findViewById(C0128R.C0129id.ll_status).setVisibility(0);
        }
        this.f440wl = ((PowerManager) getSystemService("power")).newWakeLock(26, "DoNotDimScreen");
        if (!this.unlocked) {
            this.adView = new AdView((Activity) this, AdSize.BANNER, "a14eab06dedd79f");
            this.ll_ad.addView(this.adView);
            this.adView.loadAd(new AdRequest());
        }
    }

    /* access modifiers changed from: private */
    public void check_binary() {
        if (!this.service_running) {
            JNIExec jexec = new JNIExec();
            if (jexec.jexec_cmd("chmod 777 " + data_dir + "/faceniff && " + data_dir + "/faceniff -V") != 0) {
                Log.d("FaceNiff", "no faceniff binary!");
                copy_binary();
            } else {
                try {
                    String l = jexec.readLine(0);
                    if (l == null || !l.equals("2.1")) {
                        Log.d("FaceNiff", "old faceniff binary - updating");
                        copy_binary();
                    }
                } catch (TimeoutException e) {
                    e.printStackTrace();
                }
            }
            jexec.jexec_cmd("chmod 777 " + data_dir + "/faceniff");
        }
    }

    public static boolean test_unlock(Context C) {
        if (JNIExec.exec_cmd(String.valueOf(data_dir) + "/faceniff -vvv 0.0.0.0 -U " + wifi_mac(C)) == 0) {
            return true;
        }
        return false;
    }

    private void copy_binary() {
        try {
            File f = new File(data_dir, "/faceniff");
            InputStream is = getAssets().open("faceniff");
            f.createNewFile();
            FileOutputStream fw = new FileOutputStream(f);
            byte[] b = new byte[8192];
            int total_written = 0;
            while (true) {
                int bw = is.read(b);
                if (bw < 0) {
                    Log.d("FaceNiff", "Total Bytes Written: " + total_written);
                    fw.close();
                    is.close();
                    return;
                }
                fw.write(b, 0, bw);
                total_written += bw;
            }
        } catch (IOException e) {
            e.printStackTrace();
            Log.d("FaceNiff", "Copying binary failed!");
            new FNAlert(this, "ERROR", "Unable to copy binary file!");
        }
    }

    public void flip_sessions(boolean export) {
        boolean all_ok = true;
        String src = Environment.getExternalStorageDirectory() + "/faceniff";
        String dst = String.valueOf(data_dir) + "/sessions";
        Log.d("FaceNiff", "flipping: " + export);
        if (export) {
            String tmp = src;
            src = dst;
            dst = tmp;
        }
        File dir_src = new File(src);
        dir_src.mkdir();
        File dir_dst = new File(dst);
        File[] listFiles = dir_src.listFiles();
        int length = listFiles.length;
        for (int i = 0; i < length; i++) {
            File in = listFiles[i];
            File out = new File(dir_dst, in.getName());
            try {
                out.createNewFile();
                InputStream is = new FileInputStream(in);
                OutputStream os = new FileOutputStream(out);
                byte[] buf = new byte[2048];
                while (true) {
                    int len = is.read(buf);
                    if (len <= 0) {
                        break;
                    }
                    os.write(buf, 0, len);
                }
                is.close();
                os.close();
            } catch (Exception e) {
                Log.d("FaceNiff", "Unable to copy session!");
                all_ok = false;
            }
            Log.d("FaceNiff", "Copied session: [" + in.getName() + "]");
        }
        String msg = "Operation succeeded, please restart app for the changes to take effect";
        if (export) {
            msg = "Sessions exported to `faceniff' directory inside SD card";
        }
        if (all_ok) {
            new FNAlert(f438C, export ? "Export" : "Import", msg);
        } else {
            new FNAlert(f438C, export ? "Export" : "Import", "Errors occured!");
        }
    }

    public static String wifi_ip(Context C) {
        WifiManager wifi = (WifiManager) C.getSystemService("wifi");
        if (wifi == null || !wifi.isWifiEnabled() || wifi.getConnectionInfo() == null || wifi.getConnectionInfo().getIpAddress() == 0) {
            return null;
        }
        int ii = wifi.getConnectionInfo().getIpAddress();
        return String.valueOf(ii & 255) + "." + ((ii >> 8) & 255) + "." + ((ii >> 16) & 255) + "." + ((ii >> 24) & 255);
    }

    public static String wifi_mac(Context C) {
        WifiManager wifi = (WifiManager) C.getSystemService("wifi");
        if (wifi != null) {
            return wifi.getConnectionInfo().getMacAddress();
        }
        Log.d("FaceNiff", "Wifi Not enabled");
        new FNAlert(C, "Error", "WiFi not enabled!");
        return null;
    }

    public static void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Log.d("FaceNiff", "sleep interrupted");
            e.printStackTrace();
        }
    }

    /* JADX WARNING: Code restructure failed: missing block: B:4:0x000c, code lost:
        r0 = p000me.paranoid.utils.OUI.get(f438C, r3);
     */
    /* Code decompiled incorrectly, please refer to instructions dump. */
    public static java.lang.String get_vendor(java.lang.String r3) {
        /*
            if (r3 == 0) goto L_0x0009
            int r1 = r3.length()
            r2 = 6
            if (r1 >= r2) goto L_0x000c
        L_0x0009:
            java.lang.String r0 = "Unknown"
        L_0x000b:
            return r0
        L_0x000c:
            android.content.Context r1 = f438C
            java.lang.String r0 = p000me.paranoid.utils.OUI.get(r1, r3)
            if (r0 != 0) goto L_0x000b
            java.lang.String r0 = "Unknown"
            goto L_0x000b
        */
        throw new UnsupportedOperationException("Method not decompiled: net.ponury.faceniff.C0132faceniff.get_vendor(java.lang.String):java.lang.String");
    }

    /* renamed from: net.ponury.faceniff.faceniff$service_stop_worker */
    private class service_stop_worker extends Thread {
        private service_stop_worker() {
        }

        /* synthetic */ service_stop_worker(C0132faceniff faceniff, service_stop_worker service_stop_worker) {
            this();
        }

        public void run() {
            Message m = new Message();
            m.what = 0;
            C0132faceniff.this.progressH.sendMessage(m);
            C0132faceniff.this.stopService(false);
            Message m2 = new Message();
            m2.what = 1;
            C0132faceniff.this.progressH.sendMessage(m2);
        }
    }
}
```