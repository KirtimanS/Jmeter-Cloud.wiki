# Package Usage
## Usage
The package requires some arguments like testplan (provided as *--tplan*) and key pair (provided as *--k*), for more information about all the required packages read **Arguments** section below. The way to run the package is using the below statement in terminal:

`python <path to __input__.py or to jmeter_cloud directory> --tplan <path to .jmx test plan> --k <path to .pem key>`

Examples of how to use the package:

1. `python __main__.py --tplan /User/kirtiman/jmeter/abcd.jmx --k /User/kirtiman/test.pem`
2. `python jmeter_cloud --tplan /User/kirtiman/jmeter/abcd.jmx --k /User/kirtiman/test.pem`

## Arguments
| <p align="center">Sr. No.</p> | <p align="center">Arg Name</p> | <p align="center">Arg Short Flags</p> | <p align="center">Description</p> | <p align="center">Required</p> | <p align="center">Default</p> |
| :-----: | :------: | :-------------: | :---------: | :------: | :-----: |
| 1. | Testplan | --tplan | path to (.jmx) testplan | Yes | None |
| 2. | Key | --k | path to (.pem) key pair used to create EC2 instance | Yes | None |
| 3. | CSV | --csv | path to (.csv) file that contains load test payloads | Yes, If (.jmx) has CSV Data Set Config | None |
| 4. | AWS Ami | --a | AWS ami name for EC2 instance | No | 'ami-04590e7389a6e577c' |
| 5. | EC2 Instance Type | --ins | EC2 instance type | No | 't2.medium' |
| 6. | AWS Region | --r | AWS region for EC2 instance | No | 'us-west-2' |
| 7. | Threads | --t | Number of JMeter threads (modifies .jmx) | No | As in .jmx |
| 8. | Iterations | --iter | Number of loops (modifies .jmx) | No | As in .jmx |

## Common Pitfalls

### Authentication with AWS:
  Make sure you're running the script in a Federated AWS CLI. Use whatever authentication mechanism your organization uses.

**Consequence:** If you don't authenticate properly, you will get auth errors asking you to set up credentials.

### Whitelisting subnet IP:
  If you are testing in dev, test or other environments lower than c20 you should be able to do that using just **Authentication with AWS**, however for testing in c20 and above make sure your subnet's Elastic IP Address (Look at NAT gateway in VPC section of the AWS Dashboard) is added to your kubernetes manifest.json. 
  
  **Consequence:** If you don't whitelist the subnet IP, the connection from your EC2 instance will time out with `Non HTTP response code` errors. Basically each thread connection will time out.

### Choosing the right Subnet:
  Make sure that you're choosing a subnet that allows you to create the EC2 instance (Internal subnet vs external subnet)

**Consequence:** If you don't choose the right subnet, you won't be able to create an EC2 instance
  


