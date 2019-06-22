Welcome to the hau-workshop-api wiki!

# LAB SETUP

LOG IN TO CLOUD LAB

http://13.250.86.132:800X where X is the lab number.

Username: evnoia
Password: evnoia

LOG IN TO CSRV

IP: 54.251.56.40
Username: evnoia
Password: evnoia


Installing python3 and pip3

apt-get -y update && apt-get -y install python3-pip

Installing Required Python Package

apt install -y build-essential libssl-dev libffi-dev python3-dev

apt install openssh-server

pip3 install flask
pip3 install pexpect
pip3 install netmiko

Installing Vue-JS

apt install nodejs


# NETMIKO

`from netmiko import ConnectHandler`

`device = {`
    `'device_type': 'cisco_ios',`
    `'ip':   '54.251.56.40',`
    `'username': 'evnoia',`
    `'password': 'evnoia'`
`}`

`net_connect = ConnectHandler(**device)`
`output = net_connect.send_command('show ip int brief')`
`print(output)`
`net_connect.disconnect()`

`config_commands = ['int lo1','ip address 1.1.1.1 255.255.255.0']`
                    
`output = net_connect.send_config_set(config_commands)`
`print(output)`

#APP 1 Reference

`from netmiko import ConnectHandler`
`from flask import Flask,jsonify`


`device = {`
    `'device_type': 'cisco_ios',`
    `'ip':   '54.251.56.40',`
    `'username': 'evnoia',`
    `'password': 'evnoia'`
`}`


`app = Flask(__name__)`

`@app.route('/show/<string:command>')`
`def index(command):`
    `net_connect = ConnectHandler(**device)`
    `output = net_connect.send_command(command)`
    `net_connect.disconnect()`
    `return jsonify({"response":output},200)`


`if __name__ == '__main__':`
    `app.run(debug=True,host="0.0.0.0",port=9000)`

#APP 2 Reference

`from netmiko import ConnectHandler`
`from flask import Flask,jsonify,request`


`device = {`
    `'device_type': 'cisco_ios',`
    `'ip':   '54.251.56.40',`
    `'username': 'evnoia',`
    `'password': 'evnoia'`
`}`

`app = Flask(__name__)`

`@app.route('/api/v1.0/configure', methods=['POST'])`
`def create_task():`
    `data = {`
        `"interface_id" : request.json["interface_id"],`
        `"ipv4_address" : request.json["ipv4_address"],`
        `"subnet_mask" : request.json["subnet_mask"]`
    `}`

    
    `net_connect = ConnectHandler(**device)`

    
    `config_commands = [`
        `'interface {interface_id}'.format(**data),`
        `'ip address {ipv4_address} {subnet_mask}'.format(**data)`
    `]`
                    
    `output = net_connect.send_config_set(config_commands)`
    `print(output)`
    
    `return jsonify({'status': True}), 201`
    
`if __name__ == '__main__':`
    `app.run(debug=True,host="0.0.0.0",port=9000)`

#APP 3 Reference

`from flask import Flask,render_template,request`

`app = Flask(__name__)`

`@app.route('/')`
`def index():`
    `return render_template("index.html")`

`@app.route('/configure',methods=["POST"])`
`def configure():`
    `context = request.form`
    `return render_template("configure.html",context=context)`

`if __name__ == '__main__':`
    `app.run(debug = True,host="0.0.0.0",port=9000)`