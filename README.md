oad_model("plant_model.h5")

# ---------------------------
# CLASS OUTPUT
# ---------------------------
classes={
0:("Tomato","Early Blight","Use organic fungicide"),
1:("Tomato","Healthy","No treatment needed"),
2:("Potato","Early Blight","Apply fungicide spray"),
3:("Potato","Healthy","No treatment needed"),
4:("Mango","Leaf Spot","Use neem oil spray"),
5:("Mango","Healthy","No treatment needed"),
6:("Corn","Rust Disease","Apply copper fungicide"),
7:("Corn","Healthy","No treatment needed"),
8:("Apple","Scab Disease","Use fungicide treatment"),
9:("Apple","Healthy","No treatment needed")
}

# ---------------------------
# LOGIN PAGE
# ---------------------------
@app.route("/",methods=["GET","POST"])
def login():

 if request.method=="POST":

  username=request.form["username"]
  password=request.form["password"]

  if username=="admin" and password=="1234":
   return redirect("/home")

 return render_template_string("""

 <h2>Plant Disease Detection Login</h2>

 <form method="POST">

 Username:<br>
 <input type="text" name="username"><br><br>

 Password:<br>
 <input type="password" name="password"><br><br>

 <button type="submit">Login</button>

 </form>

 """)

# ---------------------------
# HOME PAGE
# ---------------------------
@app.route("/home")
def home():

 return render_template_string("""

 <h2>Upload Plant Leaf Image</h2>

 <form action="/predict" method="post" enctype="multipart/form-data">

 <input type="file" name="image"><br><br>

 <button type="submit">Detect Disease</button>

 </form>

 """)

# ---------------------------
# PREDICTION
# ---------------------------
@app.route("/predict",methods=["POST"])
def predict():

 file=request.files["image"]
 file.save("leaf.jpg")

 img=image.load_img("leaf.jpg",target_size=(224,224))
 img=image.img_to_array(img)/255
 img=np.expand_dims(img,axis=0)

 pred=model.predict(img)

 index=np.argmax(pred)

 plant,disease,suggestion=classes[index]

 confidence=round(np.max(pred)*100,2)

 return f"""

 <h2>Prediction Result</h2>

 Plant: {plant} <br><br>

 Disease: {disease} <br><br>

 Confidence: {confidence}% <br><br>

 Suggestion: {suggestion}

 """

# ---------------------------
# RUN SERVER
# ---------------------------
app.run(debug=True)
