'use client';

export default function PersonalSite() {
  const [isEditing, setIsEditing] = useState(false);
  const [profile, setProfile] = useState({
    name: 'Your Name',
    title: 'Creator | Writer | Thinker',
    bio: 'Share your story here. Edit this section to tell your unique narrative.',
    image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&h=400&fit=crop',
    stats: [
      { label: 'Works Published', value: '12' },
      { label: 'Years Active', value: '8' },
      { label: 'Global Reach', value: '50K+' }
    ],
    featured: [
      { id: 1, title: 'The Art of Understanding', excerpt: 'Exploring the depths of human connection through contemporary thought.', category: 'Essay' },
      { id: 2, title: 'Between Worlds', excerpt: 'A meditation on finding purpose in an ever-changing landscape.', category: 'Reflection' },
      { id: 3, title: 'Pathways Forward', excerpt: 'Practical wisdom for navigating modern life with intention.', category: 'Guide' }
    ]
  });

  const [editField, setEditField] = useState(null);
  const [editValue, setEditValue] = useState('');

  const handleEditStart = (field, value) => {
    setEditField(field);
    setEditValue(value);
    setIsEditing(true);
  };

  const handleEditSave = () => {
    setProfile(prev => ({ ...prev, [editField]: editValue }));
    setIsEditing(false);
    setEditField(null);
  };

  const StatCard = ({ label, value }) => (
    <motion.div
      whileHover={{ scale: 1.05, y: -4 }}
      transition={{ type: 'spring', stiffness: 300 }}
      className="group relative bg-white/5 backdrop-blur-sm rounded-xl border border-yellow-400/20 p-6 text-center cursor-pointer hover:border-yellow-400/50 transition-all"
    >
      <div className="absolute inset-0 bg-gradient-to-br from-yellow-400/5 to-transparent rounded-xl opacity-0 group-hover:opacity-100 transition-opacity" />
      <div className="relative">
        <div className="text-3xl font-bold text-yellow-400 mb-1">{value}</div>
        <div className="text-sm text-gray-400">{label}</div>
      </div>
    </motion.div>
  );

  const FeaturedCard = ({ item }) => (
    <motion.div
      whileHover={{ scale: 1.02, y: -4 }}
      transition={{ type: 'spring', stiffness: 300 }}
      className="group bg-white/5 backdrop-blur-sm rounded-xl border border-yellow-400/20 p-6 hover:border-yellow-400/50 transition-all cursor-pointer"
    >
      <div className="flex items-start justify-between mb-3">
        <span className="text-xs font-semibold text-yellow-400 uppercase tracking-wider">{item.category}</span>
        <motion.div
          initial={{ opacity: 0, x: -10 }}
          whileHover={{ opacity: 1, x: 0 }}
          className="text-yellow-400 text-lg"
        >
          →
        </motion.div>
      </div>
      <h3 className="text-lg font-semibold text-white mb-2">{item.title}</h3>
      <p className="text-sm text-gray-400 line-clamp-2">{item.excerpt}</p>
    </motion.div>
  );

  const EditableField = ({ label, value, field }) => (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      className="mb-4"
    >
      <label className="text-xs uppercase text-gray-400 font-semibold block mb-1">{label}</label>
      {editField === field ? (
        <div className="flex gap-2">
          <input
            type="text"
            value={editValue}
            onChange={(e) => setEditValue(e.target.value)}
            className="flex-1 bg-white/10 border border-yellow-400/30 rounded-lg px-3 py-2 text-white text-sm focus:outline-none focus:border-yellow-400"
            autoFocus
          />
          <button
            onClick={handleEditSave}
            className="px-3 py-2 bg-yellow-400 text-black rounded-lg text-sm font-semibold hover:bg-yellow-300 transition"
          >
            Save
          </button>
        </div>
      ) : (
        <div
          onClick={() => handleEditStart(field, value)}
          className="text-white hover:text-yellow-400 transition cursor-pointer p-2 rounded hover:bg-white/5"
        >
          {value}
        </div>
      )}
    </motion.div>
  );

  return (
    <div className="min-h-screen bg-black text-white overflow-hidden">
      {/* Background pattern */}
      <div className="fixed inset-0 pointer-events-none">
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_20%_50%,rgba(234,179,8,0.08),transparent_50%),radial-gradient(circle_at_80%_80%,rgba(234,179,8,0.05),transparent_50%)]" />
      </div>

      {/* Header */}
      <motion.header
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="relative border-b border-yellow-400/10 backdrop-blur-sm"
      >
        <div className="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
          <motion.div
            whileHover={{ scale: 1.05 }}
            className="text-xl font-bold text-yellow-400 cursor-pointer"
          >
            Portfolio
          </motion.div>
          <button
            onClick={() => setIsEditing(!isEditing)}
            className={`px-4 py-2 rounded-lg text-sm font-semibold transition ${
              isEditing
                ? 'bg-yellow-400 text-black hover:bg-yellow-300'
                : 'bg-white/10 text-white hover:bg-white/20'
            }`}
          >
            {isEditing ? 'Done Editing' : 'Edit Profile'}
          </button>
        </div>
      </motion.header>

      {/* Hero Section */}
      <motion.section
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        transition={{ delay: 0.2 }}
        className="relative max-w-6xl mx-auto px-6 py-20"
      >
        <div className="grid md:grid-cols-2 gap-12 items-center">
          {/* Left content */}
          <motion.div
            initial={{ opacity: 0, x: -30 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ delay: 0.3 }}
          >
            <div className="mb-6">
              <h1 className="text-5xl md:text-6xl font-bold mb-4 leading-tight">
                <span className="text-white">
                  {profile.name.split(' ').map((word, i) => (
                    <motion.span
                      key={i}
                      initial={{ opacity: 0, y: 20 }}
                      animate={{ opacity: 1, y: 0 }}
                      transition={{ delay: 0.5 + i * 0.1 }}
                      className="inline-block mr-3"
                    >
                      {word}
                    </motion.span>
                  ))}
                </span>
              </h1>
              {isEditing ? (
                <EditableField label="Name" value={profile.name} field="name" />
              ) : null}
            </div>

            <div className="mb-6">
              {isEditing ? (
                <EditableField label="Title" value={profile.title} field="title" />
              ) : (
                <motion.p
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  transition={{ delay: 0.8 }}
                  className="text-xl text-yellow-400 font-medium cursor-pointer hover:text-yellow-300 transition"
                  onClick={() => handleEditStart('title', profile.title)}
                >
                  {profile.title}
                </motion.p>
              )}
            </div>

            <div className="mb-8 max-w-md">
              {isEditing ? (
                <EditableField label="Bio" value={profile.bio} field="bio" />
              ) : (
                <motion.p
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  transition={{ delay: 0.9 }}
                  className="text-gray-300 leading-relaxed cursor-pointer hover:text-white transition"
                  onClick={() => handleEditStart('bio', profile.bio)}
                >
                  {profile.bio}
                </motion.p>
              )}
            </div>

            <motion.div
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              transition={{ delay: 1 }}
              className="flex gap-4"
            >
              <motion.button
                whileHover={{ scale: 1.05 }}
                whileTap={{ scale: 0.95 }}
                className="relative px-8 py-3 bg-yellow-400 text-black font-semibold rounded-lg overflow-hidden group"
              >
                <div className="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent opacity-0 group-hover:opacity-20 animate-[shimmer_2s_infinite]" />
                <span className="relative">Get In Touch</span>
              </motion.button>
              <motion.button
                whileHover={{ scale: 1.05 }}
                whileTap={{ scale: 0.95 }}
                className="px-8 py-3 border border-yellow-400/50 text-yellow-400 font-semibold rounded-lg hover:border-yellow-400 hover:bg-yellow-400/5 transition"
              >
                View Work
              </motion.button>
            </motion.div>
          </motion.div>

          {/* Right - Image */}
          <motion.div
            initial={{ opacity: 0, scale: 0.9 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ delay: 0.4 }}
            className="relative"
          >
            <div className="relative aspect-square rounded-2xl overflow-hidden border border-yellow-400/20">
              <img
                src={profile.image}
                alt="Profile"
                className="w-full h-full object-cover"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent" />
            </div>
            <div className="absolute -bottom-4 -right-4 w-32 h-32 bg-yellow-400/10 rounded-2xl blur-3xl" />
          </motion.div>
        </div>
      </motion.section>

      {/* Stats Section */}
      <motion.section
        initial={{ opacity: 0, y: 40 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true }}
        transition={{ duration: 0.6 }}
        className="relative max-w-6xl mx-auto px-6 py-20"
      >
        <motion.h2
          initial={{ opacity: 0 }}
          whileInView={{ opacity: 1 }}
          viewport={{ once: true }}
          className="text-4xl font-bold mb-12 text-center"
        >
          <span className="text-white">By the </span>
          <span className="text-yellow-400">Numbers</span>
        </motion.h2>

        <div className="grid md:grid-cols-3 gap-6">
          {profile.stats.map((stat, i) => (
            <motion.div
              key={i}
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.15 }}
            >
              <StatCard label={stat.label} value={stat.value} />
            </motion.div>
          ))}
        </div>
      </motion.section>

      {/* Featured Work */}
      <motion.section
        initial={{ opacity: 0, y: 40 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true }}
        transition={{ duration: 0.6 }}
        className="relative max-w-6xl mx-auto px-6 py-20"
      >
        <motion.h2
          initial={{ opacity: 0 }}
          whileInView={{ opacity: 1 }}
          viewport={{ once: true }}
          className="text-4xl font-bold mb-12 text-center"
        >
          <span className="text-white">Featured </span>
          <span className="text-yellow-400">Work</span>
        </motion.h2>

        <div className="grid md:grid-cols-3 gap-6">
          {profile.featured.map((item, i) => (
            <motion.div
              key={item.id}
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.15 }}
            >
              <FeaturedCard item={item} />
            </motion.div>
          ))}
        </div>
      </motion.section>

      {/* CTA Section */}
      <motion.section
        initial={{ opacity: 0, y: 40 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true }}
        transition={{ duration: 0.6 }}
        className="relative max-w-4xl mx-auto px-6 py-20 text-center"
      >
        <motion.h2
          initial={{ opacity: 0 }}
          whileInView={{ opacity: 1 }}
          viewport={{ once: true }}
          className="text-4xl md:text-5xl font-bold mb-6"
        >
          Ready to <span className="text-yellow-400">collaborate</span>?
        </motion.h2>

        <motion.p
          initial={{ opacity: 0 }}
          whileInView={{ opacity: 1 }}
          viewport={{ once: true }}
          transition={{ delay: 0.1 }}
          className="text-gray-400 text-lg mb-8 max-w-2xl mx-auto"
        >
          Let's create something meaningful together. Reach out with ideas, opportunities, or just to say hello.
        </motion.p>

        <motion.button
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          whileHover={{ scale: 1.05 }}
          whileTap={{ scale: 0.95 }}
          className="relative px-10 py-4 bg-yellow-400 text-black font-bold text-lg rounded-lg overflow-hidden group"
        >
          <div className="absolute inset-0 bg-gradient-to-r from-transparent via-white to-transparent opacity-0 group-hover:opacity-20 animate-[shimmer_2s_infinite]" />
          <span className="relative">Start a Conversation</span>
        </motion.button>
      </motion.section>

      {/* Footer */}
      <motion.footer
        initial={{ opacity: 0 }}
        whileInView={{ opacity: 1 }}
        viewport={{ once: true }}
        className="relative border-t border-yellow-400/10 backdrop-blur-sm mt-20"
      >
        <div className="max-w-6xl mx-auto px-6 py-8 text-center text-gray-500 text-sm">
          <p>© 2024. Crafted with intention.</p>
        </div>
      </motion.footer>
    </div>
  );
}
