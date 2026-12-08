import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:http/http.dart' as http;

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const NovaApp());
}

const bg = Color(0xFF090B12);
const panel = Color(0xFF141824);
const purple = Color(0xFF8175FF);
const muted = Color(0xFF9299AD);

class NovaApp extends StatelessWidget {
  const NovaApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Nova AI',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        scaffoldBackgroundColor: bg,
        colorScheme: ColorScheme.fromSeed(
          seedColor: purple,
          brightness: Brightness.dark,
        ),
        useMaterial3: true,
      ),
      home: const ChatScreen(),
    );
  }
}

class Message {
  final String text;
  final bool user;
  final DateTime time;

  Message(this.text, this.user) : time = DateTime.now();
}

class ChatScreen extends StatefulWidget {
  const ChatScreen({super.key});

  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final controller = TextEditingController();
  final scroll = ScrollController();
  final messages = <Message>[];

  bool loading = false;
  String apiKey = '';
  String persona = 'Nova Prime';

  final personas = [
    'Nova Prime',
    'Code Architect',
    'Creative Muse',
    'Study Expert',
    'Science Expert',
  ];

  @override
  void initState() {
    super.initState();
    messages.add(Message(
      'Hello! I am Nova AI. Your intelligent assistant. '
      'Ask me anything, get coding help, learn new things, '
      'or explore your ideas. How can I help today?',
      false,
    ));
  }

  @override
  void dispose() {
    controller.dispose();
    scroll.dispose();
    super.dispose();
  }

  void moveBottom() {
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (scroll.hasClients) {
        scroll.animateTo(
          scroll.position.maxScrollExtent,
          duration: const Duration(milliseconds: 300),
          curve: Curves.easeOut,
        );
      }
    });
  }

  Future<void> configureKey() async {
    final input = TextEditingController(text: apiKey);

    await showDialog(
      context: context,
      builder: (context) => AlertDialog(
        backgroundColor: panel,
        title: const Text('Connect Nova AI'),
        content: TextField(
          controller: input,
          obscureText: true,
          decoration: const InputDecoration(
            hintText: 'Paste your Gemini API key',
            helperText: 'Get a key from Google AI Studio',
          ),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Cancel'),
          ),
          FilledButton(
            onPressed: () {
              setState(() => apiKey = input.text.trim());
              Navigator.pop(context);
            },
            child: const Text('Connect'),
          ),
        ],
      ),
    );
    input.dispose();
  }

  Future<String> askAI(String prompt) async {
    final uri = Uri.parse(
      'https://generativelanguage.googleapis.com/v1beta/'
      'models/gemini-3.5-flash-lite:generateContent',
    );

    final response = await http.post(
      uri,
      headers: {
        'Content-Type': 'application/json',
        'x-goog-api-key': apiKey,
      },
      body: jsonEncode({
        'system_instruction': {
          'parts': [
            {
              'text': 'You are Nova AI, a helpful, accurate assistant. '
                  'Your current personality is $persona. '
                  'Be clear, friendly and useful. Format code in markdown.'
            }
          ]
        },
        'contents': [
          {
            'role': 'user',
            'parts': [{'text': prompt}]
          }
        ],
        'generationConfig': {
          'temperature': 0.7,
          'maxOutputTokens': 2048
        }
      }),
    );

    final data = jsonDecode(response.body);

    if (response.statusCode != 200) {
      throw Exception(
        data['error']?['message'] ?? 'AI service error: ${response.statusCode}',
      );
    }

    return data['candidates'][0]['content']['parts']
        .map((part) => part['text'] ?? '')
        .join('\n');
  }

  Future<void> send() async {
    final prompt = controller.text.trim();
    if (prompt.isEmpty || loading) return;

    if (apiKey.isEmpty) {
      await configureKey();
      if (apiKey.isEmpty) return;
    }

    controller.clear();
    FocusScope.of(context).unfocus();

    setState(() {
      messages.add(Message(prompt, true));
      loading = true;
    });
    moveBottom();

    try {
      final answer = await askAI(prompt);
      if (!mounted) return;
      setState(() {
        messages.add(Message(answer, false));
        loading = false;
      });
    } catch (e) {
      if (!mounted) return;
      setState(() {
        messages.add(Message(
          'I could not connect to the AI service.\n\n'
          '${e.toString().replaceFirst('Exception: ', '')}',
          false,
        ));
        loading = false;
      });
    }
    moveBottom();
  }

  void newChat() {
    setState(() {
      messages
        ..clear()
        ..add(Message('New conversation started. What would you like to explore?', false));
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: bg,
        elevation: 0,
        titleSpacing: 16,
        title: Row(
          children: [
            Container(
              width: 40,
              height: 40,
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [purple, Color(0xFF36D6C2)],
                ),
                borderRadius: BorderRadius.circular(13),
              ),
              child: const Icon(Icons.auto_awesome, color: Colors.white),
            ),
            const SizedBox(width: 11),
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                const Text('Nova AI',
                    style: TextStyle(fontSize: 19, fontWeight: FontWeight.bold)),
                Row(
                  children: [
                    Container(
                      width: 7,
                      height: 7,
                      decoration: const BoxDecoration(
                        color: Color(0xFF42D6A4),
                        shape: BoxShape.circle,
                      ),
                    ),
                    const SizedBox(width: 5),
                    const Text('Your AI assistant',
                        style: TextStyle(fontSize: 11, color: muted)),
                  ],
                ),
              ],
            ),
          ],
        ),
        actions: [
          IconButton(
            tooltip: 'New chat',
            onPressed: newChat,
            icon: const Icon(Icons.add_comment_outlined),
          ),
          IconButton(
            tooltip: 'Settings',
            onPressed: configureKey,
            icon: const Icon(Icons.tune_rounded),
          ),
          const SizedBox(width: 5),
        ],
      ),
      body: Column(
        children: [
          Container(
            margin: const EdgeInsets.fromLTRB(15, 7, 15, 10),
            padding: const EdgeInsets.symmetric(horizontal: 12),
            decoration: BoxDecoration(
              color: panel,
              borderRadius: BorderRadius.circular(14),
              border: Border.all(color: Colors.white10),
            ),
            child: DropdownButtonHideUnderline(
              child: DropdownButton<String>(
                value: persona,
                isExpanded: true,
                dropdownColor: panel,
                icon: const Icon(Icons.expand_more, color: purple),
                items: personas.map((p) => DropdownMenuItem(
                  value: p,
                  child: Row(
                    children: [
                      const Icon(Icons.psychology_alt_outlined,
                          size: 19, color: purple),
                      const SizedBox(width: 10),
                      Text(p, style: const TextStyle(fontSize: 13)),
                    ],
                  ),
                )).toList(),
                onChanged: (v) {
                  if (v != null) setState(() => persona = v);
                },
              ),
            ),
          ),
          Expanded(
            child: messages.length == 1
                ? _welcome()
                : ListView.builder(
                    controller: scroll,
                    padding: const EdgeInsets.fromLTRB(15, 8, 15, 16),
                    itemCount: messages.length,
                    itemBuilder: (context, i) => _bubble(messages[i]),
                  ),
          ),
          if (loading)
            const Padding(
              padding: EdgeInsets.all(12),
              child: Row(
                children: [
                  SizedBox(
                    width: 16,
                    height: 16,
                    child: CircularProgressIndicator(
                      strokeWidth: 2,
                      color: purple,
                    ),
                  ),
                  SizedBox(width: 10),
                  Text('Nova is thinking...',
                      style: TextStyle(color: muted, fontSize: 12)),
                ],
              ),
            ),
          _composer(),
        ],
      ),
    );
  }

  Widget _welcome() {
    return Center(
      child: SingleChildScrollView(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Container(
              width: 84,
              height: 84,
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [purple, Color(0xFF32CBB9)],
                ),
                borderRadius: BorderRadius.circular(27),
                boxShadow: [
                  BoxShadow(
                    color: purple.withOpacity(.25),
                    blurRadius: 35,
                  )
                ],
              ),
              child: const Icon(Icons.auto_awesome,
                  size: 42, color: Colors.white),
            ),
            const SizedBox(height: 25),
            const Text(
              'Meet Nova AI',
              style: TextStyle(fontSize: 29, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 9),
            const Text(
              'Your ideas. Your questions. One intelligent assistant.',
              textAlign: TextAlign.center,
              style: TextStyle(color: muted, fontSize: 13),
            ),
            const SizedBox(height: 30),
            _suggestion(Icons.code, 'Write Flutter code', 'Help me build a Flutter app'),
            _suggestion(Icons.school_outlined, 'Learn something', 'Explain artificial intelligence simply'),
            _suggestion(Icons.lightbulb_outline, 'Get creative', 'Give me five innovative app ideas'),
          ],
        ),
      ),
    );
  }

  Widget _suggestion(IconData icon, String title, String prompt) {
    return Container(
      margin: const EdgeInsets.only(bottom: 10),
      child: Material(
        color: panel,
        borderRadius: BorderRadius.circular(15),
        child: InkWell(
          borderRadius: BorderRadius.circular(15),
          onTap: () {
            controller.text = prompt;
            send();
          },
          child: Padding(
            padding: const EdgeInsets.all(15),
            child: Row(
              children: [
                Icon(icon, color: purple, size: 21),
                const SizedBox(width: 12),
                Expanded(child: Text(title,
                    style: const TextStyle(fontWeight: FontWeight.w600))),
                const Icon(Icons.arrow_outward, size: 16, color: muted),
              ],
            ),
          ),
        ),
      ),
    );
  }

  Widget _bubble(Message message) {
    return Align(
      alignment: message.user ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        constraints: BoxConstraints(
          maxWidth: MediaQuery.of(context).size.width * .86,
        ),
        margin: const EdgeInsets.symmetric(vertical: 7),
        padding: const EdgeInsets.all(14),
        decoration: BoxDecoration(
          color: message.user ? const Color(0xFF5148B9) : panel,
          borderRadius: BorderRadius.circular(18),
          border: message.user ? null : Border.all(color: Colors.white10),
        ),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            if (!message.user)
              const Padding(
                padding: EdgeInsets.only(bottom: 8),
                child: Row(
                  children: [
                    Icon(Icons.auto_awesome, size: 14, color: purple),
                    SizedBox(width: 6),
                    Text('NOVA AI',
                        style: TextStyle(
                          color: purple,
                          fontSize: 10,
                          fontWeight: FontWeight.bold,
                          letterSpacing: 1.1,
                        )),
                  ],
                ),
              ),
            SelectableText(
              message.text,
              style: const TextStyle(fontSize: 14, height: 1.55),
            ),
            const SizedBox(height: 7),
            Row(
              mainAxisSize: MainAxisSize.min,
              children: [
                Text(
                  '${message.time.hour.toString().padLeft(2, '0')}:'
                  '${message.time.minute.toString().padLeft(2, '0')}',
                  style: const TextStyle(fontSize: 10, color: muted),
                ),
                if (!message.user) ...[
                  const SizedBox(width: 10),
                  InkWell(
                    onTap: () {
                      Clipboard.setData(ClipboardData(text: message.text));
                      ScaffoldMessenger.of(context).showSnackBar(
                        const SnackBar(content: Text('Response copied')),
                      );
                    },
                    child: const Icon(Icons.copy_rounded,
                        size: 14, color: muted),
                  ),
                ],
              ],
            ),
          ],
        ),
      ),
    );
  }

  Widget _composer() {
    return SafeArea(
      child: Container(
        padding: const EdgeInsets.fromLTRB(12, 12, 12, 12),
        decoration: const BoxDecoration(
          color: panel,
          border: Border(top: BorderSide(color: Colors.white10)),
        ),
        child: Row(
          children: [
            Expanded(
              child: TextField(
                controller: controller,
                minLines: 1,
                maxLines: 5,
                textCapitalization: TextCapitalization.sentences,
                onSubmitted: (_) => send(),
                decoration: InputDecoration(
                  hintText: 'Message Nova AI...',
                  hintStyle: const TextStyle(color: muted, fontSize: 13),
                  filled: true,
                  fillColor: bg,
                  contentPadding: const EdgeInsets.symmetric(
                    horizontal: 17, vertical: 14,
                  ),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(17),
                    borderSide: BorderSide.none,
                  ),
                ),
              ),
            ),
            const SizedBox(width: 9),
            Container(
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [purple, Color(0xFF6154D9)],
                ),
                borderRadius: BorderRadius.circular(15),
              ),
              child: IconButton(
                onPressed: loading ? null : send,
                icon: const Icon(Icons.arrow_upward_rounded,
                    color: Colors.white),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
