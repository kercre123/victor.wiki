How to SSH into a robot.

## Linux

1. Download the SSH key:

```
curl -o ~/ssh_root_key https://github.com/kercre123/unlocking-vector/raw/refs/heads/main/ssh_root_key
```

2. Set permissions and add the SSH key:
```
chmod 600 ~/ssh_root_key
ssh-add ~/ssh_root_key
```

3. (Optional) Add it to your bashrc so you don't have to manually add it again:
```
echo 'eval `ssh-agent` > /dev/null 2> /dev/null' >> ~/.bashrc
echo 'ssh-add $HOME/ssh_root_key > /dev/null 2> /dev/null' >> ~/.bashrc
```

4. Find your robot's IP. This can be found in the CCIS menu:
   1. Place the bot on his charger.
   2. Double click the button.
   3. Lift his lift up then down.
   4. Write down his IP address.
   5. To return to eyes, lift the lift up then down again.

5. SSH into the robot (replace <vectorip> with the actual IP address of the robot):

```
ssh root@<vectorip>
```

6. If you get something like "no mutual key...", run this then try SSHing again:
```
echo "PubkeyAcceptedKeyTypes +ssh-rsa" >>/etc/ssh/ssh_config
```
 - Note: If you got this error and want to use SCP, you'll probably have to add the `-O` argument.



