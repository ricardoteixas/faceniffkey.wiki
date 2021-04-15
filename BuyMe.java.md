```java
package net.ponury.faceniff;

import android.app.Dialog;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.net.Uri;
import android.os.Vibrator;
import android.text.ClipboardManager;
import android.util.Log;
import android.view.View;
import android.widget.AdapterView;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;

public class BuyMe implements AdapterView.OnItemClickListener {
    /* access modifiers changed from: private */

    /* renamed from: C */
    public Context f424C;
    /* access modifiers changed from: private */

    /* renamed from: ud */
    public unlockdialog f425ud = null;

    public BuyMe(Context a_C) {
        this.f424C = a_C;
    }

    public void onItemClick(AdapterView<?> adapterView, View arg1, int arg2, long arg3) {
        ((Vibrator) this.f424C.getSystemService("vibrator")).vibrate(100);
        show();
        new FNAlert(this.f424C, "Buy full version", "Please show your support by bying this app.", "OK", new DialogInterface.OnClickListener() {
            public void onClick(DialogInterface dialog, int which) {
                dialog.dismiss();
            }
        }, (DialogInterface.OnDismissListener) null);
    }

    public void show() {
        this.f425ud = new unlockdialog();
        String mac = C0132faceniff.wifi_mac(this.f424C);
        if (mac == null) {
            new FNAlert(this.f424C, "Error", "Wifi not enabled!");
            return;
        }
        final String ID = mac.toLowerCase().replace(":", "");
        TextView tv_id = (TextView) this.f425ud.findViewById(C0128R.C0129id.f435ID);
        tv_id.setText(ID);
        tv_id.setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                ((ClipboardManager) BuyMe.this.f424C.getSystemService("clipboard")).setText(ID);
                ((Vibrator) BuyMe.this.f424C.getSystemService("vibrator")).vibrate(35);
                Toast.makeText(BuyMe.this.f424C, "DEVICE ID COPIED TO CLIPBOARD", 0).show();
                Log.d("FaceNiff", "device id: '" + ID + "' copied");
            }
        });
        ((Button) this.f425ud.findViewById(C0128R.C0129id.buy)).setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                Intent intent = new Intent("android.intent.action.VIEW");
                intent.setData(Uri.parse("http://faceniff.ponury.net/buy2.php?id=" + ID));
                BuyMe.this.f424C.startActivity(intent);
            }
        });
        ((Button) this.f425ud.findViewById(C0128R.C0129id.save)).setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                File f = new File(C0132faceniff.data_dir, "/key");
                if (f.exists()) {
                    try {
                        f.delete();
                        f.createNewFile();
                    } catch (Exception e) {
                        e.printStackTrace();
                        Log.d("FaceNiff", "delete/create new file failed");
                    }
                }
                try {
                    FileWriter fw = new FileWriter(f, true);
                    String key = ((EditText) BuyMe.this.f425ud.findViewById(C0128R.C0129id.key)).getText().toString();
                    Log.d("FaceNiff", "Key={" + key + "}");
                    if (key.length() == 10) {
                        fw.write(key);
                    }
                    fw.flush();
                    fw.close();
                } catch (IOException e2) {
                    new FNAlert(BuyMe.this.f424C, "Error", "Unable to write key!, please reinstall app...");
                    Log.d("FaceNiff", "Unable to write key!");
                    e2.printStackTrace();
                }
                if (C0132faceniff.test_unlock(BuyMe.this.f424C)) {
                    Toast.makeText(BuyMe.this.f424C, "Application Unlocked - Please restart the App !!!", 0).show();
                    BuyMe.this.f425ud.dismiss();
                    return;
                }
                new FNAlert(BuyMe.this.f424C, "Invalid key", "Activation key is invalid, please try again.\n(If you previously bought FaceNiff, please use \"Request new key\" option in Options Menu)");
            }
        });
        this.f425ud.show();
    }

    public class unlockdialog extends Dialog {
        public unlockdialog() {
            super(BuyMe.this.f424C);
            setTitle("Product Key:");
            setContentView(C0128R.layout.unlock);
        }
    }
}
```