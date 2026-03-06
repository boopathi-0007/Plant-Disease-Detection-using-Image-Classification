# ---------------------------
# IMPORT LIBRARIES
# ---------------------------
import os
import numpy as np
import tensorflow as tf
from flask import Flask, request, redirect, render_template_string
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.preprocessing import image
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense
from PIL import Image
import cv2

# ---------------------------
# FLASK APP
# ---------------------------
app = Flask(__name__)

# ---------------------------
# DATASET PATH
# ---------------------------
dataset_path = "dataset"

# ---------------------------
# IMAGE DATA GENERATOR
# ---------------------------
datagen = ImageDataGenerator(rescale=1./255, validation_split=0.2)

train = datagen.flow_from_directory(
    dataset_path,
    target_size=(224,224),
    batch_size=32,
    subset="training"
)

val = datagen.flow_from_directory(
    dataset_path,
    target_size=(224,224),
    batch_size=32,
    subset="validation"
)

# ---------------------------
# CNN MODEL
# ---------------------------
model = Sequential()

model.add(Conv2D(32,(3,3),activation="relu",input_shape=(224,224,3)))
model.add(MaxPooling2D())

model.add(Conv2D(64,(3,3),activation="relu"))
model.add(MaxPooling2D())

model.add(Conv2D(128,(3,3),activation="relu"))
model.add(MaxPooling2D())

model.add(Flatten())

model.add(Dense(128,activation="relu"))

model.add(Dense(train.num_classes,activation="softmax"))

model.compile(
optimizer="adam",
loss="categorical_crossentropy",
metrics=["accuracy"]
)

# ---------------------------
# TRAIN MODEL
# ---------------------------
model.fit(train,epochs=5,validation_data=val)

model.save("plant_model.h5")

model=tf.keras.models.load_model("plant_model.h5")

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
