## Prerequisites
This version of Cloudefigo supports only Amazon Web Services (AWS) environment. Thus, an account in AWS with administrative privileges is required for this stage. Following providing the privileges described below, no administrative privileges will be needed any more.

## Cloning the Code
To get a local copy of the current code, clone it using git:
```
$ git clone https://github.com/valtmanir/Cloudefigo.git Cloudefigo
$ cd Cloudefigo
```

## Setting the IaaS Environment
1. Make sure you are using 2 different security group: remediation and production. All servers are launched into Remediation SG and move only after they pass vulnerability scan sucessfuly. 
2. Create a new instance of the latest Ubuntu and assign an [Elastic IP](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) to it. Then, install Nessus on this instance.
2. Get [Chef server](https://www.getchef.com/) and assign an Elastic IP to it as well. Cloudefigo tested with [managed-chef](https://manage.chef.io/signup) but other versions of Chef can be implmeneted as well. 
3. Create a new user and group for Cloudefigo management operations. Then, add the following policy to the group:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1413548658000",
      "Effect": "Allow",
      "Action": [
        "ec2:ModifyInstanceAttribute",
        "ec2:RunInstances",
        "ec2:CreateTags",
        "ec2:DescribeInstances"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "Stmt1413627168000",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:GetRole",
        "iam:ListRoles",
        "iam:PutRolePolicy",
        "iam:CreateInstanceProfile",
        "iam:GetInstanceProfile",
        "iam:AddRoleToInstanceProfile",
        "iam:PassRole"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "Stmt1417412719000",
      "Effect": "Allow",
      "Action": [
        "cloudtrail:DescribeTrails"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "Stmt1417412836000",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::cloud-log-trial",
        "arn:aws:s3:::cloud-log-trial/*"
      ]
    }
  ]
}
```
Note that resource names may be different between environments.<br>
4. [Generate API keys](http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html) for this user and store them for the coming steps. You can download them in excel format to ease the process, but do not forget to remove them when the getting started stages done.

## Setting Up the Management Environment
1.  Install [Python 2.7](https://www.python.org/download/releases/2.7/).
2. In order to install Pychef, the following dependencies should be installed. The first is [Python-pip](https://pypi.python.org/pypi/pip). Note that if running pip from Windows, the execution path should be the ```PYTHONPATH\Lib\site-packages``` and the pip command should be called as ```python pip```.
3. When pip installed, it is easy to install Wheel by running the following command line:
```
pip install wheel
```
4. Then install PyChef using Wheel by running (this example runs on linux):
```
wget https://pypi.python.org/packages/2.7/P/PyChef/PyChef-0.2.3-py27-none-any.whl
wheel install PyChef-0.2.3-py27-none-any.whl
```
5. Install Django web application framework by following the instructions in the following [link](https://www.djangoproject.com/download/). Note that if using pip, in some cases the MD5 checksum is incorrect, an therefore, need to add the parameter ```--trusted-host pypi.python.org```.
5.  [Amazon Web Services CLI](http://aws.amazon.com/cli/) needed to manage the credentials of the management user only. Install the AWS CLI and set the credentials using the following command:
```
$ aws configure
AWS Access Key ID [None]: (your access key id)
AWS Secret Access Key [None]: (your secret access key)
Default region name [None]: 
Default output format [None]:
```
6. Install AWS SDK (Boto) using Wheel by running (this example runs on linux):
```
wget https://pypi.python.org/packages/3.4/b/boto/boto-2.36.0-py2.py3-none-any.whl#md5=3777433a2f800450a63d44c4b91d5caf
wheel install boto-2.36.0-py2.py3-none-any.whl
```
When all set up, the configuration must be edited before any magic can happen.