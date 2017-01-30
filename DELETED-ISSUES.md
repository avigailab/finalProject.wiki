    //Intent myIntent = new Intent(LayoutActivity.this, SpeechService.class);
    //myIntent.putExtra("WORD", currentFiledName);
   // startService(myIntent);
   /* Intent intent = new Intent(LayoutActivity.this, AudioRecordService.class);
    startService(intent);*/
   /* Handler handler = new Handler();
    handler.postDelayed(new Runnable() {
        public void run() {
            //startSpeechToText(view.getId());
                    Intent intent = new Intent(LayoutActivity.this, AudioRecordService.class);
                    startService(intent);
                }
            }, 5000);*/
/*
    rowTextView.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(final View view) {
            Log.e("View", String.valueOf(view.getTag()));
            //Toast.makeText(getApplicationContext(), "Name",Toast.LENGTH_SHORT).show();
            Intent myIntent = new Intent(LayoutActivity.this, SpeechService.class);
            myIntent.putExtra("WORD", currentFiledName);
            startService(myIntent);
            Handler handler = new Handler();
            handler.postDelayed(new Runnable() {
                public void run() {
                    //startSpeechToText(view.getId());
                    Intent layoutIntent= new Intent(view.getContext(),AudioRecordActivity.class);
                    startActivity(layoutIntent);
                    Intent intent = new Intent(view.getContext(), AudioRecordService.class);
                    startService(intent);
                }
            }, 5000);
        }
    });
    // add the textview to the linearlayout
    linearLayout.addView(rowTextView);
  //  linearLayout.addView(answerTextView);
*/
 public void callTTS(){
        RequestQueue queue = Volley.newRequestQueue(this);
        //final String URL = "";
        String afterDecode="";
        try {
            afterDecode = URLEncoder.encode("hi", "UTF-8");
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
        //int fieldId = data.getIntExtra("FIELD_ID",1);
                    /*Toast.makeText(getApplicationContext(),
                            " After Algorithm "+fieldId,
                            Toast.LENGTH_SHORT).show();*/
        //final TextView answer = (TextView) findViewById(getResources().getIdentifier("answer", "id", getPackageName()));
       // Log.e("===>","!!")
        String URL= "https://wili.tukuoro.com/tukwebservice/tukwebservice_app.asmx/ParseImmidiateSingle?fieldName=date&fieldType=FreeTextNumeric&possibleValues=string&possibleValues=string&userValues="+afterDecode+"&clientId=68174861&serviceId=58469251";
        StringRequest stringRequest = new StringRequest(Request.Method.GET, URL,
                new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        Log.e("Response is",response);
                        // mTextView.setText(response);
                    }
                }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                Log.e("That didn't work!",error.toString());
                // mTextView.setText("Error");
            }
        });
        queue.add(stringRequest);
// add the request object to the queue to be executed
    }
private void getLayoutForUser() {
    Toast.makeText(this.getApplicationContext(), "on getArOb func =)",
            Toast.LENGTH_LONG).show();
    RequestQueue queue = Volley.newRequestQueue(this);
    // final ListView listView = (ListView) findViewById(R.id.layoutsList);
    String URL= "https://wili.tukuoro.com/tukwebservice/tukwebservice_app.asmx/GetLayoutsForUser?tukLogin=orayrs@gmail.com&serviceId=58469251&clientId=68174861";
    StringRequest stringRequest = new StringRequest(Request.Method.GET, URL,
            new Response.Listener<String>() {
                @Override
                public void onResponse(String response) {
                    ArrayList<Layout> arrayOfLayouts = appAdapter.getObjectsLayoutsForUser(response);
                    final ArrayList<String> stringArray = new ArrayList<String>();
                    for (int i = 0; i < 1; i++) {
                        layoutTitle.setText(arrayOfLayouts.get(i).layoutName);
                        ArrayList<Field> currentFileds = arrayOfLayouts.get(i).fields;
                        //display
                        for (int j = 0,k=0; j < currentFileds.size() && k< currentFileds.size()*2; j++,k+=2) {
                            currentFiledName = currentFileds.get(j).filedName;
                            Toast.makeText(getApplicationContext(), currentFiledName,Toast.LENGTH_SHORT).show();
                            //makeLeftMessage(currentFiledName,k);
                            try {
                                //Create instance for AsyncCallWS ,execute and wait until it done
                                //Log.e("###","before call");
                                new AsyncCall().execute().get();
                                //Log.e("###","after call");
                            } catch (InterruptedException e) {
                                e.printStackTrace();
                            } catch (ExecutionException e) {
                                e.printStackTrace();
                            }
                        }
                    }
                }
            }, new Response.ErrorListener() {
        @Override
        public void onErrorResponse(VolleyError error) {
            Log.e("Error","");
        }
    });
    // Add the request to the RequestQueue.
    queue.add(stringRequest);
}
