```java
package net.ponury.faceniff;

import android.app.Dialog;
import android.content.Context;
import android.os.AsyncTask;
import android.os.Vibrator;
import android.view.View;
import android.widget.AdapterView;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RequestNewKey implements AdapterView.OnItemClickListener {
    /* access modifiers changed from: private */

    /* renamed from: C */
    public Context f437C;
    protected EditText et_mac = null;
    protected EditText et_mail = null;
    /* access modifiers changed from: private */
    public NewKeyDialog nkd = null;

    public RequestNewKey(Context a_C) {
        this.f437C = a_C;
    }

    public void onItemClick(AdapterView<?> adapterView, View arg1, int arg2, long arg3) {
        ((Vibrator) this.f437C.getSystemService("vibrator")).vibrate(100);
        show();
    }

    public void show() {
        this.nkd = new NewKeyDialog();
        String mac = C0132faceniff.wifi_mac(this.f437C);
        if (mac == null) {
            new FNAlert(this.f437C, "Error", "Wifi not enabled!");
            return;
        }
        String ID = mac.toLowerCase().replace(":", "");
        this.et_mac = (EditText) this.nkd.findViewById(C0128R.C0129id.mac);
        this.et_mail = (EditText) this.nkd.findViewById(C0128R.C0129id.mail);
        this.et_mac.setText(ID);
        this.et_mail.findFocus();
        ((Button) this.nkd.findViewById(C0128R.C0129id.send)).setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                ((LinearLayout) RequestNewKey.this.nkd.findViewById(C0128R.C0129id.ll_waiter)).setVisibility(0);
                new SendRequest(RequestNewKey.this, (SendRequest) null).execute(new String[]{RequestNewKey.this.et_mac.getText().toString(), RequestNewKey.this.et_mail.getText().toString()});
            }
        });
        ((Button) this.nkd.findViewById(C0128R.C0129id.cancel)).setOnClickListener(new View.OnClickListener() {
            public void onClick(View arg0) {
                RequestNewKey.this.nkd.dismiss();
            }
        });
        this.nkd.show();
    }

    public class NewKeyDialog extends Dialog {
        public NewKeyDialog() {
            super(RequestNewKey.this.f437C);
            setTitle("New Key Request");
            setContentView(C0128R.layout.request_new_key);
        }
    }

    private class SendRequest extends AsyncTask<String, String, String> {
        boolean success;

        private SendRequest() {
            this.success = false;
        }

        /* synthetic */ SendRequest(RequestNewKey requestNewKey, SendRequest sendRequest) {
            this();
        }

        /* access modifiers changed from: protected */
        public String doInBackground(String... arg) {
            Matcher m;
            try {
                arg[0] = arg[0].replace(" ", "");
                arg[1] = arg[1].replace(" ", "");
                BufferedReader br = new BufferedReader(new InputStreamReader(new URL("http://faceniff.ponury.net/unlock2.php?ID=" + arg[0] + "&mail=" + arg[1] + "&send=true").openConnection().getInputStream()));
                do {
                    String line = br.readLine();
                    if (line == null) {
                        br.close();
                        return "No response from server?";
                    }
                    m = Pattern.compile("\\[([^\\]]+)\\]").matcher(line);
                } while (!m.find());
                String msg = m.group(1);
                if (!msg.startsWith("Success!")) {
                    return msg;
                }
                this.success = true;
                return msg;
            } catch (Exception e) {
                return "Unable to connect to server - is internet available?";
            }
        }

        /* access modifiers changed from: protected */
        public void onPostExecute(String arg) {
            ((LinearLayout) RequestNewKey.this.nkd.findViewById(C0128R.C0129id.ll_waiter)).setVisibility(8);
            if (this.success) {
                new FNAlert(RequestNewKey.this.f437C, "Success!", "Your new key was sent to: " + RequestNewKey.this.et_mail.getText().toString());
            } else {
                new FNAlert(RequestNewKey.this.f437C, "ERROR!", arg);
            }
            RequestNewKey.this.nkd.dismiss();
        }
    }
}
```