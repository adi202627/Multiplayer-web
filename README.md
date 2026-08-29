# Multiplayer-web
It is a web for any number you can input and you rturn the Multipliton table value
from flask import Flask, request

app = Flask(__name__)

@app.route("/", methods=["GET", "POST"])
def show_table():
    result = ""
    if request.method == "POST":
        a = int(request.form.get("num"))
        table = [f"{a} x {i} = {a * i}" for i in range(1, 11)]
        result = "<br>".join(table)

    return f"""
    <div style="text-align: center; margin-top: 50px; font-family: sans-serif;">
        <form method="post">
            Enter number: <input type="number" name="num" required>
            <input type="submit" value="Generate">
        </form>
        <div style="margin-top: 20px; font-size: 18px; line-height: 1.8;">
            {result}
        </div>
    </div>
    """

if __name__ == "__main__":
    app.run()
