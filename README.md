import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() => runApp(MangaApp());

class MangaApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'تطبيق المانجا',
      home: MangaList(),
    );
  }
}

class MangaList extends StatefulWidget {
  @override
  _MangaListState createState() => _MangaListState();
}

class _MangaListState extends State<MangaList> {
  List<dynamic> mangas = [];

  @override
  void initState() {
    super.initState();
    fetchMangas();
  }

  Future<void> fetchMangas() async {
    final response = await http.get(Uri.parse('https://api.mangadex.org/manga?limit=10'));
    if (response.statusCode == 200) {
      setState(() {
        mangas = json.decode(response.body)['data'];
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('قائمة المانجا')),
      body: ListView.builder(
        itemCount: mangas.length,
        itemBuilder: (context, index) {
          final manga = mangas[index];
          return ListTile(
            title: Text(manga['attributes']['title']['en'] ?? 'عنوان غير متوفر'),
            subtitle: Text(manga['attributes']['description']['en'] ?? 'وصف غير متوفر'),
            onTap: () {
              // انتقل إلى شاشة الفصول (أضف هذا لاحقًا)
            },
          );
        },
      ),
    );
  }
} Manga-app
Manga events
