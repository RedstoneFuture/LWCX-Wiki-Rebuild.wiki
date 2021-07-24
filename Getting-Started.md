Most players will only need to know the basic functions of LWC. That is, **protecting blocks** and **managing said protections**.

# Protection Types For All Situations

LWC have different protection types with her individual access rules. If you define your own protection, in all types only you are the owner of the block and only you (and the server staff) can change the protection type. You're also able to define the access for other peoples, like her friends, with a simple command (more info below).

| Protection | Description | Command |
|:---|:---|:---|
| Private | By default, only you can access the protection. (You are able to add players to your protection - more info below). | `/cprivate` |
| Password | The protection has a set password. You need to enter it each time you log in. This password can be shared with other players, so they can use the block as well. | `/cpassword` |
| Public | Anyone can access the protection, but no one can protect it for themselves. It's mainly useful for community chests that store items for anyone to use (or a chest in a Factions' Faction for any faction member to use). | `/cpublic` |
| Donation | Anyone can put things into the protected block, but won't be able to take anything out. This can be good for many purposes, such as collecting items from people, or crowdsourcing materials for a build. | `/cdonation` |
| Display | The contents of the protection may be viewed by others, but they will not be able to put anything in or take anything out. It's useful for basic shops, showing off items, reading books in lecterns, and so on. | `/cdisplay` |

> **Note:** Most servers will protect some blocks to 'Private' when you place them. This is the default behaviour in LWC. If you want a password chest and it's already protected, simply use the command `/cremove` and then hit your chest to remove the protection first.

# Create A New Protection

If the block isn't automatically protected after placing it, you can protect it with `/cprivate`.

<center> [[http://puu.sh/I4BW.png]] </center>

<br><br>

(Password protection is the same deal: `/cpassword <password>`.)

<center> [[http://puu.sh/I4EJ.png]] </center>

<br><br>

After the command, pay attention to what happens in the chat box once you hit enter:

<center> [[http://puu.sh/I4EQ.png]] </center>

<br><br>

Hit your chest and you'll have a protection!

<center> [[http://puu.sh/I4Fx.png]] </center>

<br><br>

# Viewing Protection Info

As a user or owner of a protection, you can use `/cinfo` on a protection which will let you view information on a protection. An example of this command is below.

<center> [[http://puu.sh/I4Wl.png]] </center>

<br><br>

Or a private protection, which you own:

<center> [[http://puu.sh/I4Xb.png]] </center>

<br><br>

You'll probably notice this has an '**Access Control List**' under it. This is covered more in the next section.

If you're an OP or have `lwc.admin`, you'll usually see something like this. (The extra info is just incase! It's never all that useful in practice.)

<center> [[http://puu.sh/I4XZ.png]] </center>

<br><br>

# Edit Access For Other Players

Private protections can have various Protection Exceptions to define who exactly can access the protection. The owner is considered just that - the owner - and cannot be removed from the protection, only by using `/cremove` on it.

You can add (and remove) the access from a protection both when creating it and after you modify it. If you wanted to add your friends at the same time you used `/cprivate` you'd use something like: `/cprivate player1 player2 ..` and then hit your protection. You'll get something like:

<center> [[http://puu.sh/I51n.png]] </center>

<br><br>

Adding player access afterwards is done with `/cmodify`.

<center> [[http://puu.sh/I51T.png]] </center><br>
<center> [[http://puu.sh/I521.png]] </center>

<br><br>

Removing player access from a protection is as easy as prepending `-`.

<center> [[http://puu.sh/I53i.png]] </center><br>
<center> [[http://puu.sh/I53m.png]] </center>

<br><br>

And finally, entire permission groups (defined in your perms plugin) can be granted to a protection by prepending `g:`. (Or denied by `-g:`.)

<center> [[http://puu.sh/I53Z.png]] </center><br>
<center> [[http://puu.sh/I549.png]] </center>

<br><br>

> **Tipp:** You can combine both player and group additions in the same command.

> **Tipp:** Towny users can grant access to town residents by prepending town: to the town name. Example: `/cprivate town:Smithtown`

<br><br>

You can grant a player to "block protection admin" to also modify access for this block. This means that they can use `/cmodify` (but not `/cremove`) to edit the protection. They will NOT be able to remove the owner and thus can only add or remove other players. This is done by prepending `@`.

<center> [[http://puu.sh/I55Q.png]] </center><br>
<center> [[http://puu.sh/I55z.png]] </center>

<br><br>

"Block protection admins" will show up in `/cinfo` short as an "admin".

<center> [[http://puu.sh/I56l.png]] </center>

<br><br>

# Further reading

* **[[Commands]]**
* **[[Protection Flags]]**
* **[[Player modes]]**
* **[[Permissions]]**