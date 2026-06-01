2026-06-01 18:28:10 AGB

Enable git's rerere:

```bash
git config rerere.enabled true
```

```bash
➜  rerere_test git:(master) f merge --no-commit dev
Auto-merging user.rb
CONFLICT (add/add): Merge conflict in user.rb
Recorded preimage for 'user.rb'
Automatic merge failed; fix conflicts and then commit the result.
```


2026-06-01 18:30:44 AGB

Modify user.rb, to add "ByeBye" at the end

```bash
➜  rerere_test git:(master) ✗ f merge --no-commit dev
Auto-merging user.rb
Automatic merge went well; stopped before committing as requested
➜  rerere_test git:(master) ✗ f s
On branch master
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   user.rb

➜  rerere_test git:(master) ✗ f d --staged
diff --git a/user.rb b/user.rb
index 61f57d1..a894107 100644
--- a/user.rb
+++ b/user.rb
@@ -1,2 +1,3 @@
Hi
Hello
ByeBye <-----
```

The conflict has been resolved successfully and we can merge again, without conflicts

2026-06-01 18:36:35 AGB

There are these files in the .git folder: preimage, postimage.

```bash
cat .git/rr-cache/c21f65b09c725b38776b436de4f0f353849e03a7/preimage
<<<<<<<
Hello
=======
Hi
>>>>>>>
```

```bash
cat .git/rr-cache/c21f65b09c725b38776b436de4f0f353849e03a7/postimage
Hi
Hello
```

